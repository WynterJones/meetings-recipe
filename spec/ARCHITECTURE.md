# System Architecture

Meetings is split into three clean, decoupled components that can run together on one Mac (`mac-local-private`) or span a private VPS + local Apple Silicon worker (`self-hosted-vault`).

```text
+-----------------------------------+        HTTPS POST /api/v1/meetings
| 1. Capture Sources                |        (dual-track stereo .m4a + Bearer)
|  - Native Swift Mac Menu-Bar App  | -----------------------------------------+
|  - Web Vault Drag & Drop Upload   |                                          |
|  - Optional Zoom Cloud Webhook    |                                          v
+-----------------------------------+                          +-------------------------------+
                                                               | 2. Single-Owner Dossier Vault |
+-----------------------------------+  Outbound HTTPS Poll     |  - Locked Web UI (/dossiers)  |
| 3. Local Transcription Worker     | <----------------------- |  - TransientAudio Queue + TTL |
|  - Polls GET /api/worker/next     |  GET /api/worker/id/audio|  - Full-Text Search Index     |
|  - Short-lived STT subprocess     | -----------------------> |  - Private /mcp Endpoint      |
|  - Local or API LLM summarizer    |  POST /complete (JSON)   |    (Streamable HTTP / stdio)  |
|  - finally: wipe local temp dir   |   -> destroys audio row  +-------------------------------+
+-----------------------------------+   -> audio URL: 410 Gone                 ^
                                                                               |
                                                                Bearer /mcp    |
                                                        +-------------------------------+
                                                        | 4. Owner's AI Agents          |
                                                        |  Claude Code / Codex / ChatGPT|
                                                        +-------------------------------+
```

---

## Component Boundaries

### 1. Single-Owner Dossier Vault (Web + API + MCP)
- **Framework-agnostic:** Build in Rails, Node, Go, or Python with SQLite (`mac-local-private`, `minimal-upload-only`) or PostgreSQL (`self-hosted-vault`).
- **Pure Core Module:** Keep briefing schema validation, speaker-label mapping, Markdown / follow-up rendering, and search query normalization decoupled from the web framework and DB driver so unit tests run headlessly in milliseconds.
- **Transient Audio Queue:** Stores uploaded audio blobs solely in a dedicated `transient_audios` table (or isolated temp folder with `0600` permissions) with a strict `expires_at` TTL. Destroyed atomically inside the same DB transaction that writes the completed transcript and briefing.
- **Concurrency Safety:** Claim jobs atomically (`FOR UPDATE SKIP LOCKED` on PostgreSQL or `BEGIN IMMEDIATE` atomic status swap on SQLite) with a stale-claim recovery window (default 20 minutes) so a crashed worker never leaves a meeting wedged in `processing`.

### 2. Local Transcription & Briefing Worker
- **Outbound-Pull Only:** Even when the vault runs on a remote VPS, the worker polls `GET /api/worker/next` over HTTPS every ~6 seconds. Zero inbound ports on the user's home network.
- **Short-Lived STT Subprocess:** Spawn the local speech model (`parakeet-mlx` or `whisper.cpp`) in a dedicated child process per meeting. Once JSON segments hit stdout, the child exits and macOS/Linux reclaims 100% of GPU and RAM immediately.
- **Dual-Track Stereo Split:** When `audio_channels == 2`, split Channel 0 (`Owner`) and Channel 1 (`Guest`) into 16 kHz mono WAVs via `ffmpeg`, skip silent channels (`volumedetect` threshold `< -58 dB`), transcribe both channels independently, and merge segments chronologically by `(start, end)`.
- **Immediate Pre-LLM Local Audio Wipe:** Delete the downloaded local audio file the moment STT succeeds — *before* calling the LLM summarizer — and wrap the entire job in a `finally` block that deletes the temp directory unconditionally.
- **Graceful LLM Fallback:** If the summarizer errors or times out, still submit the full speaker-labeled transcript with a clear fallback summary and purge the raw audio rather than losing the meeting.

### 3. Native macOS Botless Capture Client (Optional Module)
- Pure Swift (`ScreenCaptureKit` + `AVAudioEngine`), menu-bar resident, zero Electron, zero virtual audio cables.
- Records Channel 0 (Mac microphone) and Channel 1 (System audio) into local temp buffers, muxes into a single compact stereo `.m4a` on stop, uploads to `POST /api/v1/meetings` with a macOS Keychain Bearer token, and wipes local audio immediately upon HTTP `201` acknowledgment (or immediately on `Cancel & Shred`).

---

## Route & Access Control Matrix

| Route | Auth Required | Behavior |
|---|---|---|
| `GET /` | Public gate only | Unauthenticated: locked vault sign-in screen (zero meeting titles, counts, or snippets). Authenticated: redirects to `/dossiers`. |
| `GET /dossiers`, `/dossiers/:id`, `/actions` | Owner session (or `127.0.0.1` in `localhost-only`) | Classified-dossier list, single-dossier folder tabs, and cross-meeting My vs. Their Action Items view. |
| `POST /dossiers/:id/purge_audio` | Owner session + CSRF | Manual immediate audio purge button (idempotent). |
| `POST /api/v1/meetings` | Constant-time Bearer token | Multipart audio upload from Mac capture app or CLI; returns `201 { id, code, status, url }`. |
| `GET /api/worker/next` | Constant-time Worker Bearer token | Records worker heartbeat, runs expired transient-audio purge, claims next queued job. |
| `GET /api/worker/meetings/:id/audio` | Constant-time Worker Bearer token | Streams transient audio blob, or returns HTTP `410 Gone` once purged. |
| `POST /api/worker/meetings/:id/complete` | Constant-time Worker Bearer token | Saves transcript + briefing + action items, destroys `transient_audios` row atomically, stamps `audio_purged_at`. |
| `POST /api/worker/meetings/:id/fail` | Constant-time Worker Bearer token | Marks `failed` with sanitized error; optionally purges audio immediately if `purge_audio: true`. |
| `POST /mcp` | Constant-time Bearer token | Stateless Streamable HTTP JSON-RPC 2.0 MCP endpoint (405 on `GET /mcp`). |
| `POST /webhooks/zoom` *(optional)* | Zoom HMAC-SHA256 signature | Validates `x-zm-signature`, handles `endpoint.url_validation`, ingests `recording.completed` idempotently. |
| `GET /health` | Public (no sensitive data) | Returns HTTP `200` `{ ok: true, worker_online: boolean, uptime_s: number }`. |
| `GET /robots.txt` | Public | Serves `User-agent: *\nDisallow: /`. |
