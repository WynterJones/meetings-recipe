# Module: Native macOS Botless Recorder (`mac-recorder`)

## Purpose
Provide a lightweight native macOS menu-bar utility that captures dual-track call audio (your microphone + remote system audio) with zero meeting bots, zero virtual audio cables, strict explicit manual control, and immediate local audio deletion after upload.

## Platform Requirements
- macOS 13+ (`ScreenCaptureKit` audio capture) or macOS 14.2+ (CoreAudio Process Tap option)
- Native Swift 5.9+ / Swift 6 (`SwiftUI` + `AppKit` + `AVFoundation` + `ScreenCaptureKit` + `Security`)
- macOS permissions requested transparently on first capture:
  1. **Microphone** (`NSMicrophoneUsageDescription`)
  2. **Screen & System Audio Recording** (required by Apple's `ScreenCaptureKit` for system audio)

## Dual-Track Stereo Pipeline
1. Open an ephemeral per-recording scratch directory under `NSTemporaryDirectory()`.
2. Capture local microphone via `AVAudioEngine` input node -> mono 48 kHz PCM scratch file (`mic.caf`).
3. Capture system audio via `SCStream` (`capturesAudio = true`, video minimized to lowest overhead since only audio is needed) -> mono 48 kHz PCM scratch file (`sys.caf`).
4. Stream lightweight RMS audio levels to the UI meters (`micLevel`, `sysLevel`) without buffering audio in memory.
5. On **Stop & Debrief**, align sample durations and mux into a single AAC stereo `.m4a` (`Channel 0 = Mic / Owner`, `Channel 1 = System / Remote`) via `AVAssetWriter` or `ffmpeg`, immediately deleting `mic.caf` and `sys.caf`.
6. Upload the stereo `.m4a` via multipart `POST /api/v1/meetings` (`audio_channels=2`, `source=mac_tap`) using the Bearer token stored in macOS Keychain.
7. Upon HTTP `201`, immediately unlink the local `.m4a` and scratch directory.

## Mandatory Consent & Safety Rules
- **Default trigger policy is `manual-only`:** Never auto-start recording when a conferencing app opens.
- **Optional `prompt-before-record`:** May watch CoreAudio active input/output or running call apps (Zoom, Google Meet browser tab, Slack Huddle, Teams, FaceTime) to pop a quiet non-recording prompt pill (*"Zoom call active — Start recording?"*), capturing zero audio until explicitly clicked.
- **Active Recording Pill:** While recording, keep a floating always-visible non-intrusive pill on screen showing elapsed `MM:SS`, active mic/sys bars, **Stop & Debrief**, and **Cancel & Shred**.
- **`Cancel & Shred`:** Stops both capture streams immediately, removes all scratch files, and sends zero bytes over the network.
- **Keychain Only:** Store the API token in macOS Keychain (`kSecClassGenericPassword`), never plaintext files or `UserDefaults`.
- **Optional Start-at-Login:** Expose a clean toggle using `SMAppService.mainApp`.
