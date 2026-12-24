# ADR 02 — Immediate Raw-Audio Purge (Zero Audio Retention)

## Status
Accepted

## Context
Retaining raw call audio indefinitely turns a simple notes tool into a high-liability storage vault. Audio files consume gigabytes quickly, contain off-hand remarks people never intended to archive permanently, and widen the blast radius if a laptop or server backup is ever exposed. In practice, once an accurate timestamped transcript and structured briefing exist, almost nobody replays raw recordings.

## Decision
Enforce **strict zero-audio-retention by default (`zero_audio_retention: true`)**:
1. Uploaded audio lives strictly in an isolated `transient_audios` queue with a hard TTL (`expires_at`, default 24 hours).
2. The local transcription worker unlinks its temporary local audio file right after speech-to-text succeeds — before even calling the LLM summarizer — and deletes its temp directory in a `finally` block regardless of success or failure.
3. On `POST /api/worker/meetings/:id/complete`, the vault persists the transcript and briefing and destroys the `transient_audios` record inside the exact same database transaction, stamping `audio_purged_at`.
4. Subsequent requests to `GET /api/worker/meetings/:id/audio` return HTTP `410 Gone`, and the dossier displays an `AUDIO PURGED` receipt stamp.
5. An automatic TTL sweeper wipes any orphaned or failed audio rows if a worker crashes.

## Consequences
- Storage stays tiny (kilobytes of text per hour of calls instead of hundreds of megabytes).
- Privacy risk drops dramatically — neither the vault server nor the worker machine accumulates historical audio files.
- Re-transcribing a past call with a newer speech model is intentionally traded away in exchange for verifiable zero-audio-retention. Users who explicitly want temporary audio retention must opt out during the interview and document it in `.recipe/decisions.md`.
