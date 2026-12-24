# Interactive Interview Protocol

This interview settles two things before any application code gets written:
1. **Confirm the user's Living Intent Stack (`IKIGAI.md`, `VERIFY.md`, `NEVER.md`).**
2. **Write a validated `.recipe/lock.yaml` and `.recipe/decisions.md` inside the user's new repository** so the generated Meetings app matches their exact stack, capture workflow, speech engine, summarizer, auth, and retention rules.

Keep it crisp and direct. Never turn setup into a 25-question survey.

---

## Step 1 — Auto-Detect Environment First (Zero Questions Needed)

Run lightweight, read-only local checks before asking the user anything (when shell execution is available; otherwise ask concisely):

- **OS & Architecture:** `uname -sm` (note whether macOS runs on Apple Silicon `arm64`, which unlocks native `ScreenCaptureKit` + `parakeet-mlx`)
- **Web & Native Runtimes:** `ruby`, `node`, `go`, `python3`, `swift`, `sqlite3`, `psql`, `docker`
- **Audio & Local AI Tools:** `ffmpeg`, `ffprobe`, `parakeet-mlx`, `whisper-cli`, `claude`, `ollama`
- **Workspace Root:** `~/Work`, `~/Projects`, `~/Code`, or `~/dev`

Present a 4–6 line summary of what you found so the user knows you already checked their setup.

---

## Step 2 — Confirm the Living Intent Stack First

Before picking stacks or modules, confirm *why* the user wants this app, *what proves it works*, and *what privacy/UI rules it refuses*:

1. Show the recipe's root `IKIGAI.md` (`Reason`, `For`, `Without it`, `Never`, `Enough`, `Verdict`) as a starting draft.
2. Confirm whether that fits or needs a quick edit (keep `Reason` to one crisp sentence with no `"and"`). If the user decides they don't need to build it (`Verdict: Don't do this project.`), stop cleanly without scaffolding code.
3. Briefly confirm `VERIFY.md` (especially the zero-audio-retention `410 Gone` check and explicit manual recording check) and `NEVER.md`.

---

## Step 3 — Ask At Most 7 Questions

Follow `interview/questions.yaml`. Rules:

1. **Skip or pre-fill anything resolved by auto-detection** (for example, don't recommend native macOS `ScreenCaptureKit` or MLX on a Linux-only machine).
2. **Present a recommended default for every question** so the user can simply reply "defaults" or change 1–2 lines.
3. **Group into 1–2 short batches**, never 7 drawn-out back-and-forth turns.
4. **Always explicitly confirm two safety choices:**
   - Explicit manual recording trigger (default — never silent surprise auto-recording).
   - Strict zero-audio-retention toggle (`true` by default — immediate raw-audio purge after transcription).

---

## Step 4 — Resolve Conflicts & Confirm the Build Plan

Validate choices before generating files:

- **macOS Native Capture (`mac-recorder`)** requires macOS 14.2+ (or macOS 13+ for `ScreenCaptureKit`) and Swift. If the user is on Linux or Windows, automatically fall back to `manual-upload` or `zoom-webhook` and omit `mac-recorder`.
- **Local MLX Parakeet (`parakeet-mlx`)** requires Apple Silicon macOS (`arm64`). On Intel Mac or Linux, default to `whisper-cpp` (local) or `whisper-api`.
- **`localhost-only` auth** MUST bind strictly to `127.0.0.1` (`::1`). Never allow `localhost-only` on a public VPS — switch to `magic-link` or `oidc-pkce` automatically if deploying remotely.
- **If `zero_audio_retention` is set to `false`**, record the explicit retention policy and TTL in `.recipe/decisions.md` and still enforce owner-only authentication on every audio download URL.

Present a compact **Build Plan Summary**:
- New repo folder & app name (default: `~/Work/my-meetings`)
- Starting profile (`mac-local-private`, `self-hosted-vault`, or `minimal-upload-only`)
- Target stack (`rails`, `node`, `go`, or `python`) + database (`sqlite` or `postgres`)
- Capture method, transcription engine, and LLM summarizer
- Owner auth mode and zero-audio-retention setting
- Enabled modules (and explicitly omitted modules)
- What Phase 1 will prove end-to-end first

Wait for a quick confirmation ("looks good" or tweaks) before scaffolding.

---

## Step 5 — Initialize the User's Repo, Intent Stack & Lockfile

Inside the **user's new target directory** (never inside `meetings-recipe`):

1. Run `git init -b main` and add a strict `.gitignore` (excluding `.env*`, local DBs, temp audio folders, `*.m4a`, `*.wav`, `*.mp3`, build outputs).
2. Copy the confirmed `IKIGAI.md`, `VERIFY.md`, and `NEVER.md` to the new repo root.
3. Write `.recipe/lock.yaml` validated against `interview/profile.schema.json`.
4. Write `.recipe/decisions.md` documenting the user's interview answers, consent workflow, retention setting, stack rationale, and detected tool versions.
5. Start immediately with `phases/P1-core-vault-and-purge-pipeline.md`.
