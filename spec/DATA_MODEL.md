# Data Model & Briefing Schema

Four compact tables capture the entire lifecycle of a meeting dossier without ORM sprawl. Use PostgreSQL (`jsonb` + GIN full-text index) or SQLite (`TEXT` JSON columns + FTS5 virtual table).

---

## Tables

### 1. `meetings`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer PK | Auto-increment primary key |
| `code` | String (unique) | Human-readable dossier code (`MTG-0001`, `MTG-0002`, ...) |
| `title` | String (max 180) | Default `"Untitled Briefing"`, refined by summarizer if generic |
| `source` | Enum String | `mac_tap`, `upload`, `zoom_webhook`, `manual` |
| `external_ref` | String (nullable, unique) | Idempotency key for external webhooks (e.g. `zoom:<uuid>`) |
| `status` | Enum String | `queued`, `processing`, `ready`, `failed` |
| `classification` | Enum String | `CLASSIFIED`, `EYES ONLY`, `TOP SECRET`, `INTERNAL` (default `CLASSIFIED`) |
| `recorded_at` | Timestamp (UTC) | When the meeting took place |
| `duration_seconds` | Integer (nullable) | Measured via `ffprobe` during transcription |
| `participants` | JSON Array of Strings | Resolved speaker/participant names |
| `speaker_map` | JSON Object | Maps raw labels to real names (e.g. `{"Guest": "Sam Patel"}`) |
| `tags` | JSON Array of Strings | 2–5 lowercase topic tags |
| `executive_summary` | Text | Direct 2–4 sentence plain-English briefing |
| `decisions` | JSON Array of Objects | `[{ "text": string, "owner": string, "timestamp": "MM:SS" }]` |
| `open_questions` | JSON Array of Objects | `[{ "question": string, "raised_by": string, "timestamp": "MM:SS", "resolved": false }]` |
| `hidden_signals` | JSON Array of Objects | `[{ "category": "subtext|risk|opportunity|open_loop|quote", "title": string, "detail": string, "quote": string, "timestamp": "MM:SS" }]` |
| `transcript_segments` | JSON Array of Objects | `[{ "speaker": string, "start": number, "end": number, "text": string }]` |
| `transcript_text` | Text | Flattened searchable transcript (`[MM:SS] Speaker: text`) |
| `audio_format` | String | Original container extension (`m4a`, `wav`, `mp3`, `mp4`, `webm`) |
| `audio_channels` | Integer (`1` or `2`) | `2` triggers dual-track `Owner` / `Guest` channel separation |
| `audio_purged_at` | Timestamp (nullable) | Populated the moment transient audio is destroyed |
| `worker_claimed_at` | Timestamp (nullable) | Used for stale-job recovery (`> 20 min`) |
| `processing_error` | Text (nullable) | Sanitized failure note if `status == "failed"` |
| `notes_model` | String | e.g. `parakeet-tdt-0.6b-v3 + claude-sonnet` |
| `created_at` / `updated_at` | Timestamps | Standard audit timestamps |

**Required Indexes:**
- Unique index on `code`
- Partial unique index on `external_ref` where not null
- Index on `recorded_at DESC` and `status`
- Full-text search index over `code`, `title`, `executive_summary`, `transcript_text`, `participants`, and `tags`

### 2. `action_items`
Dedicated relational table so cross-meeting **My Action Items** vs. **Their Action Items** queries and completion toggles are fast and indexed.

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer PK | Auto-increment primary key |
| `meeting_id` | FK -> `meetings.id` | `ON DELETE CASCADE` |
| `owner_type` | Enum String | **`mine`** or **`theirs`** (mandatory split!) |
| `owner_name` | String (max 80) | Owner's configured name or the other participant's real name |
| `title` | String (max 300) | Clear, concrete action starting with a verb |
| `context` | Text (nullable) | Brief why/supporting detail grounded in the transcript |
| `due_hint` | String (nullable) | Explicit timing mentioned on the call (e.g. `"Before Friday"`) |
| `priority` | Enum String | `high`, `normal`, `low` (default `normal`) |
| `completed` | Boolean | Default `false` |
| `completed_at` | Timestamp (nullable) | Set when marked done |
| `position` | Integer | Stable display ordering |

**Required Indexes:**
- Index on `meeting_id`
- Composite index on `(owner_type, completed)`

### 3. `transient_audios`
Strictly short-lived binary queue table (or pointer to an isolated `0600` temp file on disk when using SQLite for large uploads).

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer PK | Auto-increment primary key |
| `meeting_id` | FK -> `meetings.id` | Unique, `ON DELETE CASCADE` |
| `filename` | String | Sanitized filename (never trusted as a filesystem path) |
| `content_type` | String | Validated audio/video MIME type |
| `byte_size` | Integer | `1 .. MAX_UPLOAD_BYTES` (default 180 MB) |
| `data` / `temp_path` | Binary or Path | Encrypted/isolated transient bytes |
| `expires_at` | Timestamp | Mandatory TTL (default `created_at + 24 hours`) |
| `created_at` | Timestamp | Creation time |

**Invariant:** `meeting.audio_purged?` is `true` **if and only if** `meeting.audio_purged_at IS NOT NULL` AND zero rows exist in `transient_audios` for that `meeting_id`.

### 4. `worker_heartbeats`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer PK | Auto-increment primary key |
| `name` | String (unique) | Worker identifier (e.g. `mac-worker`) |
| `hostname` | String | Local host label |
| `models` | String | Loaded STT + LLM label |
| `active_meeting_id` | Integer (nullable) | Currently processing meeting ID |
| `last_seen_at` | Timestamp | Worker considered online when `< 90 seconds` old |

---

## Speaker Rename Propagation Rule

When a user or `/mcp` calls `rename_speaker(ref, raw_speaker, new_name)`:
1. Merge `{ raw_speaker: new_name }` into `meetings.speaker_map`.
2. Recompute `meetings.participants` by applying `speaker_map` to every distinct raw speaker in `transcript_segments` without destructively overwriting the raw segments.
3. Update `action_items.owner_name = new_name` for any item on that meeting where `owner_name == raw_speaker`.
4. Render mapped names everywhere in the UI, Markdown export, follow-up drafts, and `/mcp` outputs.

See `spec/contracts/meeting-briefing.schema.json` for the exact machine-readable LLM output contract.
