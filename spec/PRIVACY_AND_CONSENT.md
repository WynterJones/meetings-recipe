# Privacy, Zero-Audio-Retention & Explicit Recording Consent

Botless meeting recording only stays trustworthy if two engineering boundaries are treated as hard invariants rather than marketing promises: **strict zero-audio-retention** and **explicit manual recording consent**.

---

## Part 1 — Strict Zero-Audio-Retention Pipeline

When `retention.zeroAudioRetention` is `true` (the default across all profiles), raw audio MUST pass through a narrow, deterministic deletion funnel:

```text
[1. Local Capture / Upload]
       |  Stored strictly in isolated temp path / transient_audios row with hard TTL
       v
[2. Worker Downloads Audio to Ephemeral Temp Dir (0700)]
       |
       v
[3. Short-Lived Local STT Subprocess (Parakeet MLX / Whisper.cpp)]
       |
       +---> IMMEDIATELY unlink local audio file (before LLM call even starts)
       |
       v
[4. LLM Summarizer Extracts Structured Briefing JSON]
       |
       v
[5. POST /api/worker/meetings/:id/complete]
       |  Atomic DB transaction:
       |   - Persist transcript, summary, decisions, action items, open questions, hidden signals
       |   - Stamp meetings.audio_purged_at = NOW()
       |   - DELETE FROM transient_audios WHERE meeting_id = :id
       |
       v
[6. Worker finally: shutil.rmtree(tmpdir, ignore_errors=True)]
       |
       v
[7. Proof Endpoint: GET /api/worker/meetings/:id/audio -> HTTP 410 Gone]
```

### Mandatory Safeguards
1. **Atomic Completion Purge:** Destroying the server's `transient_audios` record MUST occur inside the exact database transaction that transitions the meeting to `ready`.
2. **Pre-LLM Local Delete + `finally` Wipe:** The worker deletes the local audio file right after STT finishes (before waiting on the LLM) AND removes its entire temporary working directory inside a `finally` block so crashes, timeouts, or `SIGTERM` never strand raw call recordings on disk.
3. **Mac Capture Immediate Wipe:** Once `POST /api/v1/meetings` returns HTTP `201`, the Mac app deletes its local temporary `.m4a` and PCM scratch buffers immediately. If the user clicks `Cancel & Shred`, local buffers are deleted immediately without uploading a single byte.
4. **Orphaned Audio TTL Sweeper:** Every worker poll (`GET /api/worker/next`), worker heartbeat, and scheduled sweeper deletes any `transient_audios` record past `expires_at` (default 24 hours; configurable down to 1 hour) and stamps `audio_purged_at`.
5. **Manual Panic Purge:** Every queued or failed dossier exposes a `Purge Audio Now` action (`POST /dossiers/:id/purge_audio`) so the owner can destroy transient bytes immediately at any time.
6. **Observable Proof:** After completion, `audio_purged: true` appears on the dossier UI (`AUDIO PURGED` stamp), in `/mcp` payloads, and `GET /api/worker/meetings/:id/audio` returns HTTP `410 Gone`.

---

## Part 2 — Explicit Recording Consent Rules (Fixing the Auto-Record Gotcha)

Several closed local meeting apps (most famously **Anarlog's** background auto-record behavior) burned user trust by automatically starting recordings the instant a microphone or conferencing app went active. Surprise recording creates immediate legal exposure in two-party / all-party consent jurisdictions and breaks trust on personal or off-the-record calls.

Every implementation of this recipe MUST enforce these five consent rules:

1. **Manual Record Trigger Is the Only Default (`triggerPolicy: "manual-only"`):**
   - Launching the Mac menu-bar app NEVER begins capturing audio automatically when Zoom, Google Meet, Slack, FaceTime, or Teams opens.
   - Recording begins **only** when the user explicitly clicks **Start Record** (or clicks the explicit **Start Recording** button inside an optional opt-in `"Call detected — Start recording?"` prompt pill).
   - Silent background auto-recording MUST NOT be shipped as a default mode.
2. **Unmistakable Active-Recording Indicator:**
   - While capturing, display a persistent menu-bar recording badge AND an unobtrusive on-screen floating pill showing: active app/call label, live elapsed timer (`MM:SS`), live mic/system level meters, **Stop & Debrief**, and **Cancel & Shred**.
3. **Instant `Cancel & Shred` Escape Hatch:**
   - If someone says "let's keep this off the record" mid-call, clicking **Cancel & Shred** stops capture immediately, wipes all local PCM/M4A buffers from disk, and never uploads anything to the vault.
4. **First-Run Participant Disclosure Reminder:**
   - On first launch (and optionally in the pre-record prompt), remind the owner in plain English:
     > *"No bot joins your call. Let participants know you are recording for notes before you press Start, and follow one-party or all-party consent laws in your jurisdiction."*
5. **Zero External Leakage & Search Engine Blocking:**
   - All HTML responses send `X-Robots-Tag: noindex, nofollow, noarchive`, `Referrer-Policy: no-referrer`, and `Content-Security-Policy: frame-ancestors 'none'`.
   - `/robots.txt` serves `Disallow: /`.
   - Unauthenticated requests to any vault or API route return zero meeting titles, participant names, counts, or transcript fragments.
