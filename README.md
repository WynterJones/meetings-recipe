<div align="center">

<img src="./assets/meetings-logo-transparent.png" alt="Meetings — Private Botless Mac Meeting Recorder and Local AI Dossier Vault" width="360" />

### **Build your own botless Mac meeting recorder, local AI notes pipeline, and private `/mcp` dossier vault.**

*An [Open Recipe](https://openrecipe.wynter.ai) — not open source. Zero lines of app code. Point Claude Code, Codex, or Antigravity at this repo: it confirms your Living Intent Stack (`IKIGAI.md`, `VERIFY.md`, `NEVER.md`), asks up to 7 quick questions, and builds your own private meeting notetaker from scratch.*

[![Open Recipe](https://img.shields.io/badge/Open_Recipe-v1.0.0-C8962E?style=flat-square)](./SPEC_VERSION)
[![App Code](https://img.shields.io/badge/App_Code-0_Lines-0E1116?style=flat-square)](./OPEN_RECIPE.md)
[![Privacy](https://img.shields.io/badge/Audio_Retention-Zero_Purged-B4232A?style=flat-square)](./spec/PRIVACY_AND_CONSENT.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-52525B?style=flat-square)](./LICENSE)

<br />

<img src="./assets/dossier-desk.png" alt="Warm archival manila dossier folder, red wax seal, brass pen, and desktop microphone on a dark charcoal tactical desk" width="100%" />

<sub><em>Zero bots joining calls. Zero retained raw audio. Full explainer and live dossier preview at <a href="https://meetingnotes.wynter.ai">meetingnotes.wynter.ai</a>.</em></sub>

</div>

---

## Start in 10 Seconds

Clone this recipe and point **Claude Code**, **Codex**, **Antigravity**, **Cursor**, or **OpenCode** at it:

```bash
git clone https://github.com/WynterJones/meetings-recipe.git
cd meetings-recipe
```

Then paste one prompt into your coding agent:

```text
Read AGENTS.md and interview me to build my own private botless Meetings app with zero audio retention and /mcp search.
```

Your coding agent will:
1. **Auto-detect** your OS, Apple Silicon support, installed runtimes (`ruby`, `node`, `go`, `python3`, `swift`, `ffmpeg`), local speech tools (`parakeet-mlx`, `whisper.cpp`), and local LLMs (`claude`, `ollama`).
2. **Confirm your Living Intent Stack first** — review [`IKIGAI.md`](./IKIGAI.md), [`VERIFY.md`](./VERIFY.md), and [`NEVER.md`](./NEVER.md) so the build matches your exact privacy and consent rules.
3. **Interview you** in `<= 7` focused questions to pick your starting profile, web stack, capture method, transcription engine, summarizer, auth mode, and zero-audio-retention toggle.
4. **Scaffold a fresh repository** for *your* app with your confirmed intent stack, validated `.recipe/lock.yaml`, and `.recipe/decisions.md`.
5. **Build and verify in 4 clean vertical slices** — proving upload -> local transcribe -> immediate audio purge first, then the classified-dossier UI, native macOS botless capture, and private `/mcp` search.

> **No application source code lives here.** You own 100% of the code your agent writes, in your preferred language, running locally on your Mac or your own VPS, with zero monthly subscription lock-in.

---

## Why Meetings Is Architected This Way

Most AI meeting tools force an ugly trade-off: invite a noisy cloud bot into your client calls (Otter, Fireflies), or pay monthly for a closed desktop app that traps your transcripts or surprises you with background auto-recording (Granola, Anarlog). This recipe distills a cleaner personal setup:

- **Botless Dual-Track Mac Capture** — a lightweight native Swift menu-bar recorder uses macOS `ScreenCaptureKit` + `AVAudioEngine` to record your mic on Channel 0 and Zoom/Meet/Slack system audio on Channel 1. No bot joins the call and no virtual audio cables (like BlackHole) are needed.
- **Explicit Manual Trigger & Consent First** — recording never starts silently behind your back. You click Start Record (after letting the room know), see a clear active timer pill, and can click `Cancel & Shred` at any second ([`spec/PRIVACY_AND_CONSENT.md`](./spec/PRIVACY_AND_CONSENT.md)).
- **Strict Zero-Audio-Retention Pipeline** — raw audio exists only for the seconds it takes local Apple Silicon MLX (`parakeet-mlx`) or `whisper.cpp` to transcribe. The moment transcript and notes land, raw audio bytes are destroyed on both server and worker (`410 Gone`), backed by a hard TTL sweeper for failed jobs.
- **Classified-Dossier Clarity + Action Split** — every call lands on a calm archival manila dossier sheet with real folder tabs (`Briefing`, `Action Items`, `Hidden Signals`, `Transcript`), splitting **My Action Items** from **Their Action Items** alongside Timestamped Decisions, Open Questions, and Hidden Signals (`subtext`, `risk`, `opportunity`, `open_loop`, `quote`).
- **Private `/mcp` Endpoint for AI Agents** — Claude Code, Codex, Antigravity, and ChatGPT can search past calls, list your open commitments, pull insights, and draft crisp follow-up emails directly from your private vault (`list_meetings`, `get_meeting`, `search_meetings`, `list_action_items`, `export_followup`).

---

## Choose Your Starting Profile

During the interview, your agent recommends one of three curated profiles:

| Profile | Best For | What It Wires Up |
|---|---|---|
| **[`mac-local-private`](./profiles/mac-local-private.yaml)** *(Recommended for solo Mac)* | 100% local Mac, zero cloud | Localhost vault + SQLite, native Swift ScreenCaptureKit recorder, local `parakeet-mlx` or `whisper.cpp`, local `claude -p` or Ollama, localhost-only auth, strict zero-audio-retention, local `/mcp` |
| **[`self-hosted-vault`](./profiles/self-hosted-vault.yaml)** | VPS dossier vault + Mac capture | Self-hosted Postgres vault (magic link or OIDC single-owner auth) + native Mac recorder + outbound-pull local MLX/Whisper worker (zero open home ports) + remote Streamable HTTP `/mcp` |
| **[`minimal-upload-only`](./profiles/minimal-upload-only.yaml)** | Fastest web build, zero Swift | Web drag-and-drop audio vault + local `whisper.cpp` or `parakeet-mlx` + single-owner auth + strict zero-audio-retention + classified-dossier UI |

*Stack-agnostic by design: choose Rails, Node, Go, or Python during the interview.*

---

## Optional Modules

Only the modules you select during the interview get built into your app:

| Module | What It Adds |
|---|---|
| [`mac-recorder.md`](./modules/mac-recorder.md) | Native Swift menu-bar app using `ScreenCaptureKit` + `AVAudioEngine` for dual-track stereo capture, explicit manual trigger, visible recording pill, Keychain token storage, and instant `Cancel & Shred` |
| [`local-mlx-worker.md`](./modules/local-mlx-worker.md) | Outbound-pull local transcription daemon running `parakeet-mlx` or `whisper.cpp` inside a short-lived subprocess (zero idle GPU/RAM) with `finally` temp-file wipe |
| [`mcp-server.md`](./modules/mcp-server.md) | Private Streamable HTTP & stdio `/mcp` endpoint exposing `list_meetings`, `get_meeting`, `search_meetings`, `list_action_items`, and `export_followup` |
| [`zoom-webhook.md`](./modules/zoom-webhook.md) | Optional HMAC-SHA256 verified Zoom Cloud `recording.completed` webhook ingest with idempotent deduplication |
| [`followup-drafts.md`](./modules/followup-drafts.md) | One-click plain-language follow-up email and Markdown debrief generator grounded strictly in the call's decisions and split action items |

---

## Phased Build Gates

`AGENTS.md` enforces four bounded vertical slices backed by declarative acceptance scenarios and synthetic transcript fixtures:

1. **[Phase 1 — Core Vault & Zero-Retention Purge Pipeline](./phases/P1-core-vault-and-purge-pipeline.md):** Locked single-owner vault, audio upload -> local transcription -> structured briefing extraction -> immediate raw-audio destruction (`410 Gone`) + TTL sweeper.
2. **[Phase 2 — Classified Dossier UI & Action Split](./phases/P2-classified-dossier-ui-and-action-split.md):** Manila folder tabs (`Briefing`, `Action Items`, `Hidden Signals`, `Transcript`), **My Action Items vs. Their Action Items**, Open Questions, speaker renaming, Markdown export, and native `<dialog>` shred confirmation.
3. **[Phase 3 — Native macOS Botless Capture App](./phases/P3-native-mac-botless-capture.md):** Pure Swift menu-bar app capturing dual-track mic + system audio with explicit manual start, visible recording indicator, and zero virtual drivers.
4. **[Phase 4 — Private `/mcp` Endpoint for AI Agents](./phases/P4-private-mcp-endpoint.md):** Authenticated Streamable HTTP + stdio `/mcp` endpoint verified with real client round-trips and full `VERIFY.md` sign-off.

<details>
<summary><strong>Repository Map</strong></summary>

```text
meetings-recipe/
├── README.md                                          # Overview, 1-click prompt, profiles, modules
├── IKIGAI.md                                          # Reason for being — confirmed before code
├── VERIFY.md                                          # Human-observable laws proven on the live app
├── NEVER.md                                           # Aesthetic anchor + privacy, consent & UI refusals
├── AGENTS.md                                          # Agent entry point & 10 non-negotiable rules
├── CLAUDE.md / GEMINI.md                              # 1-line pointers -> AGENTS.md
├── OPEN_RECIPE.md                                     # The Open Recipe format standard
├── SPEC_VERSION                                       # Semver (1.0.0)
├── LICENSE                                            # MIT License
├── assets/                                            # Real sticker logo, icon, favicons & desk artwork
├── interview/
│   ├── protocol.md                                    # Auto-detect + intent stack + <=7 questions
│   ├── questions.yaml                                 # Conditional 7-question interview graph
│   └── profile.schema.json                            # JSON Schema for .recipe/lock.yaml
├── profiles/
│   ├── mac-local-private.yaml                         # 100% local Mac, zero cloud
│   ├── self-hosted-vault.yaml                         # VPS dossier vault + Mac capture + pull worker
│   └── minimal-upload-only.yaml                       # Web drop-zone + local whisper
├── spec/
│   ├── PRINCIPLES.md                                  # Core tenets & explicit non-goals
│   ├── ARCHITECTURE.md                                # Decoupled 3-part architecture & route matrix
│   ├── DATA_MODEL.md                                  # Meetings, Briefings, Action Split, Transient Audio
│   ├── DESIGN_SYSTEM.md                               # Archival manila dossier & tactical desk tokens
│   ├── PRIVACY_AND_CONSENT.md                         # Zero-audio-retention pipeline & explicit consent rules
│   ├── API_AND_MCP.md                                 # REST, Worker Pull, and /mcp tool contracts
│   └── contracts/
│       ├── meeting-briefing.schema.json               # Strict JSON Schema for extracted briefings
│       └── mcp-tools.json                             # Machine-readable /mcp tool manifest
├── decisions/
│   ├── 01-botless-system-audio-over-meeting-bots.md
│   ├── 02-immediate-raw-audio-purge.md
│   ├── 03-split-my-vs-their-action-items.md
│   ├── 04-single-owner-vault-over-multi-tenant-saas.md
│   └── 05-explicit-manual-record-trigger-and-consent.md
├── phases/
│   ├── P1-core-vault-and-purge-pipeline.md
│   ├── P2-classified-dossier-ui-and-action-split.md
│   ├── P3-native-mac-botless-capture.md
│   └── P4-private-mcp-endpoint.md
├── modules/
│   ├── mac-recorder.md
│   ├── local-mlx-worker.md
│   ├── mcp-server.md
│   ├── zoom-webhook.md
│   └── followup-drafts.md
└── acceptance/
    ├── scenarios.yaml                                 # Black-box Given/When/Then scenarios
    └── fixtures/
        ├── synthetic-meeting-transcript.json          # Realistic dual-track transcript fixture
        ├── expected-briefing-output.json              # Expected split actions, decisions & signals
        └── invalid-requests.json                      # Auth, size, HMAC & MCP error fixtures
```

</details>

---

## License

MIT — use this recipe freely to build your own private botless meeting recorder and AI dossier vault. Your generated codebase and transcripts belong completely to you.

---

<div align="center">
<sub>An <a href="https://openrecipe.wynter.ai">Open Recipe</a> by <a href="https://wynter.ai">Wynter Jones</a> · Explainer &amp; live dossier preview at <a href="https://meetingnotes.wynter.ai">meetingnotes.wynter.ai</a>.</sub>
</div>
