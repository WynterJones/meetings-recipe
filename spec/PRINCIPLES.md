# Core Principles & Non-Goals

Every architectural choice in Meetings flows from six concrete principles. If a proposed feature fights these principles, leave it out.

## 1. Botless Capture Beats Meeting Bots
Inviting a third-party "Notetaker Bot" into Zoom, Google Meet, or Slack Huddles changes the energy of every room and hands raw audio to a vendor cloud. Recording your own microphone and local system audio natively on macOS (`ScreenCaptureKit` + `AVAudioEngine`) keeps every call human and gives you clean two-channel speaker separation for free (Channel 0 = You, Channel 1 = Remote participants).

## 2. Explicit Consent & Manual Control Always Win
Botless capture carries a higher ethical bar than visible bots. A meeting recorder must never turn itself on silently in the background without an explicit user action. The default trigger is manual start (or an optional non-recording "Start recording?" prompt pill), backed by an obvious active-recording indicator, a one-click `Cancel & Shred` button, and clear participant disclosure before recording begins.

## 3. Raw Audio Is Transient Fuel, Never an Archive
People rarely replay a 45-minute call recording once they have an accurate searchable transcript and briefing — yet raw audio is the highest-liability asset on disk. By default (`zero_audio_retention: true`), audio bytes exist only long enough for local speech-to-text to finish, then disappear permanently from both vault storage and temporary worker directories.

## 4. Split Commitments Change Follow-Through
A flat bullet list of "Action Items" blurs what *you* promised to send with what *someone else* promised to deliver. Separating **My Action Items** from **Their Action Items** in the schema, UI, Markdown export, and `/mcp` tools turns meeting notes into a real daily queue instead of a write-only archive.

## 5. Single-Owner Vault Over Multi-Tenant Complexity
Strip out organizations, role matrices, billing seats, public share URLs, and email invites. One owner signs in (or binds strictly to `127.0.0.1`), sees every dossier instantly, and grants private `/mcp` access only to their own AI clients via a Bearer token.

## 6. Local Compute First, Zero Idle Overhead
Modern Apple Silicon transcribes an hour of dual-track call audio locally in seconds with `parakeet-mlx` or `whisper.cpp`. Running speech-to-text inside a short-lived child process guarantees the OS reclaims 100% of GPU and unified memory the moment a call finishes.

---

## Explicit Non-Goals
- **No multi-tenant workspaces, team seats, or public share links** (`/share/:id` is explicitly prohibited).
- **No silent background auto-recording** enabled by default.
- **No permanent media player or audio waveform archive** when `zero_audio_retention: true`.
- **No Electron wrapper or virtual audio drivers** (such as BlackHole) for macOS capture.
- **No inbound firewall holes** on a user's home network to reach a local worker.
