# ADR 01 — Botless System-Audio Capture Over Meeting Bots

## Status
Accepted

## Context
Cloud meeting assistants (Otter, Fireflies, Read.ai) work by spawning headless browser bots that join Zoom, Google Meet, or Microsoft Teams as a visible participant. That breaks rapport on client and partner calls, triggers waiting-room delays, gets blocked by host settings, and routes raw audio straight through third-party cloud infrastructure. Early local alternatives often required installing fragile virtual audio drivers (such as BlackHole) and configuring Multi-Output Audio MIDI devices that constantly broke Bluetooth headphones.

## Decision
Capture call audio natively on macOS using Apple's built-in `ScreenCaptureKit` (or CoreAudio Process Tap on macOS 14.2+) for remote system audio paired with `AVAudioEngine` for the local microphone, muxed into a single compact dual-track stereo `.m4a`:
- **Channel 0 (Left):** Local microphone (`Owner`)
- **Channel 1 (Right):** Remote system audio (`Guest`)

Zero bots join any call, zero virtual audio cables are installed, and headphone switching stays intact.

## Consequences
- Every conferencing platform works automatically (Zoom, Google Meet, Slack Huddles, FaceTime, Teams, Discord, browser calls) without fragile per-platform integrations.
- Dual-track channel separation gives the transcription worker near-perfect separation between the vault owner and remote speakers without relying solely on noisy diarization models.
- Because no bot announces itself in the participant roster, explicit manual recording control and verbal participant disclosure become mandatory safeguards (see [ADR 05](./05-explicit-manual-record-trigger-and-consent.md)).
