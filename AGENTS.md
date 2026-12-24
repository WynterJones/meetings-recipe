# Meetings — Open Recipe Agent Entry Point

You are reading an **Open Recipe**: a zero-code, agent-buildable specification for **Meetings**, a private botless meeting recorder, local AI transcription + briefing pipeline, classified-dossier web vault, and private `/mcp` server.

Your job is to **interview the user**, tailor the architecture to their stack, capture workflow, speech engine, LLM, auth, and retention rules, and **build their own personal version from scratch** in a target folder they choose — NOT inside this recipe repository.

---

## Strict Order of Operations

Follow these steps in order. Do not skip directly to writing code.

1. **Read the Living Intent Stack and core specs (now):**
   - `IKIGAI.md` *(reason for being — the filter and tie-breaker for every scope decision)*
   - `VERIFY.md` *(human-observable laws that prove the live build works)*
   - `NEVER.md` *(aesthetic anchor plus strict privacy, consent, and visual refusals)*
   - `spec/PRINCIPLES.md`
   - `spec/ARCHITECTURE.md`
   - `spec/PRIVACY_AND_CONSENT.md`
   - `spec/DATA_MODEL.md`
2. **Confirm the Living Intent Stack & run the interview (`interview/protocol.md` + `interview/questions.yaml`):**
   - Auto-detect the user's OS, CPU architecture (Apple Silicon vs. x86), installed runtimes (`ruby`, `node`, `go`, `python3`, `swift`, `ffmpeg`), local speech engines (`parakeet-mlx`, `whisper-cli`/`whisper.cpp`), local LLMs (`claude`, `ollama`), and workspace folder first.
   - Share this repo's `IKIGAI.md`, `VERIFY.md`, and `NEVER.md` as starting drafts and confirm or tailor the user's own copies (keep `IKIGAI.md` to the exact 6 headings and a one-sentence `Reason` with no `"and"`). If their verdict is `"Don't do this project."`, stop cleanly without scaffolding code.
   - Ask at most **7 concise questions** (skip anything already decided by detection unless ambiguous) and recommend one profile from `profiles/`.
   - Confirm the target folder for the user's new app repository, then write `IKIGAI.md`, `VERIFY.md`, `NEVER.md`, `.recipe/lock.yaml` (validated against `interview/profile.schema.json`), and `.recipe/decisions.md` inside **their** new app repo.
3. **Read the remaining specs, contracts, ADRs, phases, and enabled modules:**
   - Always read `spec/DESIGN_SYSTEM.md`, `spec/API_AND_MCP.md`, `spec/contracts/meeting-briefing.schema.json`, and `spec/contracts/mcp-tools.json`.
   - Read all 5 ADRs in `decisions/` before designing the capture pipeline, purge worker, database schema, or UI.
   - Execute phases strictly in order:
     - `phases/P1-core-vault-and-purge-pipeline.md`
     - `phases/P2-classified-dossier-ui-and-action-split.md`
     - `phases/P3-native-mac-botless-capture.md` *(when macOS capture is enabled)*
     - `phases/P4-private-mcp-endpoint.md` *(when `/mcp` is enabled)*
   - Implement only the opt-in modules listed in `.recipe/lock.yaml` from `modules/`.
4. **Verify every phase exit gate against `acceptance/scenarios.yaml`, `acceptance/fixtures/`, and the user's `VERIFY.md`** before advancing.

---

## Non-Negotiable Rules (Never Violate)

1. **`IKIGAI.md`, `VERIFY.md`, and `NEVER.md` govern every decision.** Confirm them before writing `.recipe/lock.yaml` or any source code.
2. **Strict Zero-Audio-Retention by default (`decisions/02-immediate-raw-audio-purge.md`).** When `zero_audio_retention` is `true` (default), raw audio bytes exist strictly in transient storage during transcription, are destroyed in the same transaction that persists the completed transcript/briefing, are wiped locally inside a `finally` block regardless of success or failure, and return HTTP `410 Gone` once purged. A TTL sweeper purges orphaned/failed transient audio automatically.
3. **Explicit manual recording trigger — never silent surprise auto-recording (`decisions/05-explicit-manual-record-trigger-and-consent.md`).** The native capture app MUST default to manual start (or an opt-in non-recording "Start recording?" prompt pill). Never auto-start recording in the background by default. Always display an unmistakable active-recording indicator with elapsed timer and a one-click `Cancel & Shred` button.
4. **Botless dual-track capture over meeting bots (`decisions/01-botless-system-audio-over-meeting-bots.md`).** On macOS, capture Microphone (`AVAudioEngine`) on Channel 0 and System Audio (`ScreenCaptureKit` or CoreAudio Process Tap) on Channel 1 into a single stereo file. Zero third-party bots join calls, and zero virtual drivers (BlackHole) are required.
5. **First-class My Action Items vs. Their Action Items split (`decisions/03-split-my-vs-their-action-items.md`).** Action items MUST be structured and surfaced in two distinct buckets (`mine` vs. `theirs`) across the extraction schema, database table, dossier UI, Markdown export, and `/mcp` tools.
6. **Single-owner locked vault (`decisions/04-single-owner-vault-over-multi-tenant-saas.md`).** Every dossier route, API endpoint, and `/mcp` call requires verified owner authentication (or explicit localhost-only binding in `mac-local-private`). Emit `X-Robots-Tag: noindex, nofollow, noarchive`, serve `Disallow: /` in `/robots.txt`, and never ship public share links.
7. **Short-lived local STT subprocesses for zero idle GPU/RAM.** When running local MLX Parakeet or Whisper.cpp inside a long-running worker daemon, spawn transcription in a fresh subprocess so the OS reclaims 100% of GPU and unified memory immediately when the job finishes.
8. **Outbound-pull worker only.** In split vault + local worker setups, the worker polls the vault outbound over authenticated HTTPS. Never ask the user to expose inbound home ports.
9. **Grounded extraction only.** The summarizer must return strict schema-validated JSON (`Executive Summary`, `Timestamped Decisions`, `My vs. Their Action Items`, `Open Questions`, `Hidden Signals`). If LLM extraction fails, still save the raw transcript and purge the audio rather than losing the meeting.
10. **Honest verification & recorded deviations.** Never mark a `VERIFY.md` box `[x]` from code inspection or mocks. Record every user deviation in `.recipe/decisions.md`.
