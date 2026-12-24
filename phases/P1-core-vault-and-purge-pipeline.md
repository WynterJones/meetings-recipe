# Phase 1 — Core Vault & Zero-Retention Audio Purge Pipeline

> **Goal:** Prove the complete privacy-critical spine end-to-end in one session: locked single-owner vault, audio upload -> local transcription -> structured briefing extraction -> atomic raw-audio purge (`410 Gone`) + TTL sweeper.

---

## Scope

1. **Pure Core Module (Headless, Unit-Tested):**
   - Briefing JSON validator conforming to `spec/contracts/meeting-briefing.schema.json` (validating `executive_summary`, `decisions`, `action_items` split by `mine`/`theirs`, `open_questions`, `hidden_signals`).
   - Speaker-map resolver (`display_speaker`, `rename_speaker` propagation across participants and action items).
   - Follow-up & Markdown exporter (omitting `hidden_signals` by default on external follow-ups).
2. **Database Schema & Locked Vault Spine:**
   - Implement the 4 tables from `spec/DATA_MODEL.md`: `meetings`, `action_items`, `transient_audios`, `worker_heartbeats`, plus full-text search index.
   - Implement the configured owner auth mode from `.recipe/lock.yaml` (`localhost-only` bound strictly to `127.0.0.1`, `magic-link`, or `oidc-pkce`).
   - Emit strict privacy headers (`X-Robots-Tag: noindex, nofollow, noarchive`, `Referrer-Policy: no-referrer`, `frame-ancestors 'none'`) and `/robots.txt` (`Disallow: /`).
   - Implement `GET /health` returning `{ ok: true, worker_online, uptime_s }` (zero meeting data).
3. **Upload, Pull-Worker Queue & Atomic Purge:**
   - `POST /api/v1/meetings` (Bearer auth, file type + size validation, creates `queued` meeting + `transient_audios` row with `expires_at`).
   - `GET /api/worker/next` (heartbeat + expired-TTL sweeper + atomic job claim with 20-minute stale recovery).
   - `GET /api/worker/meetings/:id/audio` (streams bytes while queued/processing, returns **`410 Gone`** once purged).
   - `POST /api/worker/meetings/:id/complete` (persists transcript, briefing, split `action_items`, stamps `audio_purged_at`, and destroys `transient_audios` inside the exact same DB transaction).
   - `POST /api/worker/meetings/:id/fail` + manual `POST /dossiers/:id/purge_audio`.
4. **Local Transcription & Briefing Worker:**
   - Outbound-pull loop calling `GET /api/worker/next` (or direct local queue runner for `mac-local-private`).
   - Short-lived STT subprocess (`parakeet-mlx`, `whisper.cpp`, or configured engine) splitting stereo Channel 0 (`Owner`) and Channel 1 (`Guest`) via `ffmpeg`.
   - Unlink local audio file immediately after STT finishes (before LLM call) and wipe temp dir in `finally`.
   - Call configured summarizer (`claude -p --json-schema`, Ollama, Anthropic, or OpenAI) with graceful transcript-only fallback if LLM fails.

---

## Exit Gate (Must All Pass Before Phase 2)

Verify against `acceptance/scenarios.yaml` (`P1`):
- [ ] `AC-P1-01`: Unauthenticated access to `/` or `/api/v1/meetings` leaks zero meeting data and returns locked gate / `401`.
- [ ] `AC-P1-02`: Uploading a real audio file (or running the synthetic fixture through the briefing extractor) populates Executive Summary, Timestamped Decisions, My vs. Their Action Items, Open Questions, Hidden Signals, and Transcript.
- [ ] `AC-P1-03`: Immediately upon completion, `audio_purged` is `true`, `GET /api/worker/meetings/:id/audio` returns HTTP `410 Gone`, and the worker's temp directory contains zero audio files.
- [ ] `AC-P1-04`: Expired transient audio rows are purged automatically by the TTL sweeper.

Update `.recipe/lock.yaml` (`phases.P1: passed`) before starting Phase 2.
