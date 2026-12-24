# Module: Outbound-Pull Local Transcription Worker (`local-mlx-worker`)

## Purpose
Run fast, offline Apple Silicon (`parakeet-mlx`) or cross-platform (`whisper.cpp`) speech-to-text plus structured LLM briefing extraction on the user's own hardware — with zero idle GPU/RAM footprint, zero open inbound home ports, and guaranteed local temp-file destruction.

## Execution Model

### 1. Outbound-Pull Polling Loop
- Polls `GET /api/worker/next` with `Authorization: Bearer <WORKER_TOKEN>` every `POLL_SECONDS` (default `6`).
- Reports worker metadata (`name`, `hostname`, `models`) on every poll so the vault knows the worker is online.
- Never listens on any inbound network port. Works behind residential NAT, hotel Wi-Fi, or corporate firewalls without port forwarding.

### 2. Short-Lived STT Subprocess (Zero Idle RAM)
- Never keep MLX or Whisper model weights resident in the long-running polling daemon.
- For each claimed job, spawn a dedicated short-lived subprocess (`transcribe_once`):
  1. Probe container duration and channel count via `ffprobe`.
  2. If `audio_channels == 2` and file has `>= 2` channels:
     - Extract Channel 0 -> 16 kHz mono WAV (`owner.wav`) and Channel 1 -> 16 kHz mono WAV (`remote.wav`) via `ffmpeg`.
     - Check each WAV with `ffmpeg -af volumedetect`; skip tracks below `-58 dB` to avoid hallucinated silence text.
     - Transcribe `owner.wav` labeled with configured `ownerName` and `remote.wav` labeled `Guest`, then merge segments chronologically by `(start, end)`.
  3. Otherwise extract a single 16 kHz mono WAV and transcribe with `Speaker 1`.
  4. Print structured JSON (`duration_seconds`, `dual_track`, `segments`) to stdout and exit immediately so macOS/Linux reclaims 100% of GPU and memory.

### 3. Supported Engines
- **Apple Silicon MLX (Recommended on M-series Macs):** `parakeet-mlx` (`mlx-community/parakeet-tdt-0.6b-v3`), chunked at `120s` with `15s` overlap for multi-hour stability.
- **Cross-Platform Offline:** `whisper.cpp` (`whisper-cli -m ggml-large-v3-turbo.bin -oj`).
- **Cloud Fallback (Opt-in):** OpenAI Whisper or Deepgram API when local compute is absent.

### 4. Immediate Pre-LLM Wipe & Structured Extraction
- The moment STT returns segments, **delete the downloaded local audio file immediately** before calling the LLM summarizer.
- Invoke the configured summarizer (`claude -p --output-format json --json-schema ...`, local Ollama structured JSON, Anthropic API, or OpenAI API) strictly against `spec/contracts/meeting-briefing.schema.json`.
- Enforce grounded extraction: zero corporate buzzwords, explicit `mine` vs. `theirs` split, timestamped decisions, open questions, and hidden signals.
- If the LLM fails, still POST the full transcript with a clear fallback summary so the meeting is preserved and server audio is still purged.
- Wrap the entire job in a `finally` block that deletes the temporary directory unconditionally.
