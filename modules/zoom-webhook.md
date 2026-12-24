# Module: Optional Zoom Cloud Webhook (`zoom-webhook`)

## Purpose
Allow users who already record select calls with Zoom Cloud Recording to automatically ingest finished audio into their private vault, transcribe locally, extract a structured dossier, and purge the transient audio copy immediately.

## Security & Verification
- Endpoint: `POST /webhooks/zoom`
- Fail closed (`503 Service Unavailable`) if `ZOOM_WEBHOOK_SECRET_TOKEN` is blank.
- Verify Zoom's HMAC-SHA256 signature on every request using constant-time comparison:
  - Message: `v0:<x-zm-request-timestamp>:<raw_request_body>`
  - Expected header `x-zm-signature`: `v0=<hex(HMAC_SHA256(secret, message))>`
  - Return HTTP `401 Unauthorized` on invalid or missing signature.
- Handle Zoom's `endpoint.url_validation` challenge by returning `{ plainToken, encryptedToken: HMAC_SHA256(secret, plainToken) }`.

## Idempotent Ingest Flow (`recording.completed`)
1. Extract meeting `uuid` and compute `external_ref = "zoom:<uuid>"`. If a meeting with that `external_ref` already exists, return HTTP `200` immediately without duplicating.
2. Select the lightest audio-first recording asset from `payload.object.recording_files` (prefer `M4A` / `audio_only`, fall back to `MP4`).
3. Download using Zoom's short-lived `download_token` Bearer header (following safe `https://` redirects only, with strict timeouts and `MAX_UPLOAD_BYTES` enforcement).
4. Enqueue as `source: "zoom_webhook"`, `audio_channels: 1`, with transient audio subject to the exact same immediate post-transcription purge and TTL sweeper.
5. Note clearly in setup docs that Zoom Cloud Recording itself retains files in the user's Zoom account according to their Zoom auto-delete policy — this module purges the copy inside the private vault immediately after transcription.
