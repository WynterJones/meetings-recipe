# API & Private `/mcp` Contract

All programmatic endpoints use constant-time Bearer token comparison (`Authorization: Bearer <TOKEN>`). Never fail open in production when the token env var is blank.

---

## 1. Ingest & Vault REST API (`/api/v1/*`)

### `POST /api/v1/meetings`
Upload a captured or pre-recorded audio/video file for local transcription and immediate audio purge.
- **Content-Type:** `multipart/form-data`
- **Fields:**
  - `audio` *(required file)*: `.m4a`, `.mp3`, `.wav`, `.mp4`, `.webm`, `.ogg`, `.flac` (max `MAX_UPLOAD_BYTES`, default 180 MB)
  - `title` *(optional string, max 180)*
  - `source` *(optional enum)*: `mac_tap` | `upload` | `zoom_webhook` | `manual`
  - `audio_channels` *(optional integer)*: `1` or `2` (pass `2` for dual-track Mac capture)
  - `recorded_at` *(optional ISO-8601 timestamp)*
  - `classification` *(optional enum)*: `CLASSIFIED` | `EYES ONLY` | `TOP SECRET` | `INTERNAL`
- **Responses:**
  - `201 Created`: `{ "id": 14, "code": "MTG-0014", "status": "queued", "url": "https://vault.example/dossiers/14" }`
  - `401 Unauthorized`: `{ "error": "unauthorized" }`
  - `413 Payload Too Large`: `{ "error": "file_too_large" }`
  - `422 Unprocessable Entity`: `{ "error": "unsupported_media_type" }`

### `GET /api/v1/meetings?q=<query>&status=<status>&limit=<1..100>`
Returns summary objects for matching dossiers.

### `GET /api/v1/meetings/:id`
Returns the full dossier object (executive summary, decisions, open questions, hidden signals, split action items, mapped transcript segments, `audio_purged` status).

---

## 2. Outbound-Pull Worker API (`/api/worker/*`)

Protected by `MEETINGS_WORKER_TOKEN` (may fall back to `MEETINGS_API_TOKEN` in single-token setups).

| Endpoint | Purpose |
|---|---|
| `GET /api/worker/next?name=<worker>&models=<label>` | Records heartbeat, runs expired transient-audio TTL purge, atomically claims oldest `queued` (or stale `processing`) job with transient audio. Returns `{ "job": null }` or `{ "job": { id, code, title, source, audio_format, audio_channels, recorded_at, audio_path, byte_size } }`. |
| `GET /api/worker/meetings/:id/audio` | Streams raw transient audio bytes for the claimed job. Returns **`410 Gone`** once purged. |
| `POST /api/worker/meetings/:id/complete` | Accepts structured JSON matching `spec/contracts/meeting-briefing.schema.json` + `transcript_segments` + `duration_seconds` + `notes_model`. Persists dossier, destroys `transient_audios` row inside the same DB transaction, stamps `audio_purged_at`, and returns `200 { "ok": true, "id": 14, "code": "MTG-0014", "audio_purged": true }`. |
| `POST /api/worker/meetings/:id/fail` | Accepts `{ "error": string, "purge_audio": boolean }`, marks meeting `failed`, optionally purges audio immediately. |
| `POST /api/worker/heartbeat` | Updates `worker_heartbeats.last_seen_at` and runs expired audio sweeper. |

---

## 3. Private `/mcp` Endpoint (Streamable HTTP + Optional stdio)

Exposes your meeting vault to Claude Code, Codex, Antigravity, and ChatGPT over JSON-RPC 2.0 Streamable HTTP (`POST /mcp`, returning `405 Method Not Allowed` on `GET /mcp`) and/or a local stdio wrapper for `mac-local-private`.

### Required Core Tools (5)

1. **`list_meetings`**
   - **Inputs:** `{ status?: "queued"|"processing"|"ready"|"failed", limit?: integer (default 20, max 100) }`
   - **Returns:** Recent dossier summaries including `code`, `title`, `recorded_at`, `participants`, `executive_summary`, `open_my_action_items`, `open_their_action_items`, `decisions_count`, `open_questions_count`, `hidden_signals_count`, and `audio_purged`.
2. **`get_meeting`**
   - **Inputs:** `{ ref: string }` *(numeric ID or dossier code like `"MTG-0014"`)*
   - **Returns:** Complete dossier — `executive_summary`, `decisions`, `my_action_items`, `their_action_items`, `open_questions`, `hidden_signals`, speaker-mapped `transcript_segments`, and `audio_purged_at`.
3. **`search_meetings`**
   - **Inputs:** `{ query: string, limit?: integer (default 15, max 50) }`
   - **Returns:** Full-text search hits across titles, executive summaries, spoken transcripts, tags, and mapped participant names.
4. **`list_action_items`**
   - **Inputs:** `{ owner_type?: "mine"|"theirs"|"all" (default "mine"), completed?: boolean (default false), limit?: integer (default 40, max 200) }`
   - **Returns:** Open (or filtered) action items tagged with `meeting_code`, `meeting_title`, `owner_type`, `owner_name`, `title`, `context`, `due_hint`, and `priority`.
5. **`export_followup`**
   - **Inputs:** `{ ref: string, format?: "email"|"markdown"|"slack" (default "email"), include_hidden_signals?: boolean (default false) }`
   - **Returns:** A ready-to-send follow-up draft grounded strictly in the call's decisions, split **My Commitments / Your Next Steps**, and Open Questions — omitting private `hidden_signals` by default so internal subtext/risks never leak into an external client email!

### Recommended Helper Tools (3)
- **`complete_action_item`** `{ id: integer, completed?: boolean }` — mark an action item done or reopen it.
- **`rename_speaker`** `{ ref: string, raw_speaker: string, new_name: string }` — map a raw speaker label across transcript and action items.
- **`delete_meeting`** `{ ref: string }` — permanently shred a dossier and cascade-delete its action items.

See `spec/contracts/mcp-tools.json` for exact JSON Schema input definitions.
