# Phase 3 — Native macOS Botless Capture App

> **Goal:** Capture Zoom, Google Meet, Slack Huddles, Teams, and browser calls directly from your Mac menu bar with zero meeting bots, zero virtual audio cables, strict manual recording control, and instant local cleanup after upload.

*(Skip cleanly and set `phases.P3: skipped` in `.recipe/lock.yaml` when building `minimal-upload-only` or on non-macOS systems.)*

---

## Scope

Follow `modules/mac-recorder.md` and `spec/PRIVACY_AND_CONSENT.md`:

1. **Pure Swift Menu-Bar Application (SwiftPM + SwiftUI + AppKit):**
   - Zero Electron, zero third-party virtual audio drivers (no BlackHole).
   - Uses macOS `ScreenCaptureKit` (or CoreAudio Process Tap on macOS 14.2+) for remote system audio and `AVAudioEngine` for the local microphone.
   - Captures both sources into isolated temporary PCM scratch files and muxes them on stop into a single compact dual-track stereo `.m4a` (`Channel 0 = Owner Mic`, `Channel 1 = Remote System Audio`).
2. **Explicit Manual Trigger & Consent Safeguards:**
   - Default policy is **`manual-only`**: zero recording begins until the user explicitly clicks **Start Record**.
   - Optional opt-in **`prompt-before-record`** mode may watch CoreAudio/running conferencing apps and show a non-recording prompt pill (*"Call detected — Start recording?"*), still capturing zero bytes until explicitly clicked.
   - First-launch notice reminds the owner to tell participants before pressing Start.
   - While recording, keep an obvious floating status pill on screen with live elapsed time, dual mic/system level bars, **Stop & Debrief**, and **Cancel & Shred**.
3. **Keychain Auth, Resilient Upload & Local Wipe:**
   - Store the vault Bearer token strictly in macOS Keychain (never `UserDefaults` or plaintext plist).
   - On **Stop & Debrief**, POST stereo `.m4a` (`audio_channels=2`, `source=mac_tap`) to `POST /api/v1/meetings`.
   - On HTTP `201`, immediately unlink local `.m4a` and PCM scratch files and display a clickable link to the queued dossier.
   - On **Cancel & Shred**, stop capture immediately and delete all local temp audio with zero network upload.
   - If the vault is temporarily offline during upload, keep the encrypted/private pending file in an isolated app-support queue with an explicit Retry or Shred button (auto-expiring after 24h).

---

## Exit Gate (Must All Pass Before Phase 4)

Verify against `acceptance/scenarios.yaml` (`P3`):
- [ ] `AC-P3-01`: Opening a conferencing app while the menu-bar app is idle does NOT auto-start recording in default `manual-only` mode.
- [ ] `AC-P3-02`: Clicking **Start Record** -> speaking into mic + playing remote audio -> clicking **Stop & Debrief** produces a stereo (`2`-channel) upload, triggers local dual-track transcription, purges server and local audio, and leaves zero temp `.m4a`/`.wav` files on disk.
- [ ] `AC-P3-03`: Clicking **Cancel & Shred** mid-recording sends zero bytes to the server and removes all local scratch audio immediately.

Update `.recipe/lock.yaml` (`phases.P3: passed` or `skipped`) before starting Phase 4.
