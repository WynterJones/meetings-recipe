# NEVER.md

Clear boundaries keep a personal meeting vault calm, private, and trustworthy from commit one.

## Aesthetic Anchor (3 Lines)
- **Surface:** Warm archival manila paper dossiers (`#F5EFE2`) resting on a deep gunmetal tactical desk (`#0E1116`), separated by subtle structural shifts (`#161B22`) and crisp `#262D38` hairlines.
- **Type:** Tall condensed dossier display headings (`Barlow Condensed`) paired with clean geometric sans body copy (`Plus Jakarta Sans`) and tabular monospace (`JetBrains Mono`) strictly for file codes (`MTG-0014`) and timestamps (`04:18`).
- **Accent:** Brass gold (`#C8962E`) for primary controls, crimson ink (`#B4232A`) strictly for rubber-ink stamps and destructive modals, verified green (`#1C6B46`) for completed debriefs, and slate (`#384558`) for `AUDIO PURGED` stamps.

## Privacy, Consent & Recording Refusals
- **NEVER retain raw call audio after transcription completes** when `zero_audio_retention: true` (the default). Wipe bytes from server storage, local temp directories, and Mac upload caches immediately, and enforce a hard TTL sweeper for failed jobs.
- **NEVER silently auto-record calls by default.** Never ship a default background mode that secretly records Zoom, Meet, or mic audio the moment a call opens. Always require an explicit user click (or an explicit click on a visible "Start recording?" prompt pill) before capturing audio, and always keep an obvious active-recording indicator plus a one-click `Cancel & Shred` button on screen.
- **NEVER join calls with a third-party meeting bot** or require fragile virtual audio drivers (such as BlackHole) on macOS.
- **NEVER expose any meeting title, snippet, participant name, count, or transcript without valid owner authentication** (session or constant-time Bearer token). No public share URLs, no search-engine indexing.
- **NEVER open inbound ports on a home machine** to reach a local transcription worker. The worker always pulls outbound over HTTPS.

## Visual & Layout Refusals
- **NEVER turn the dossier aesthetic into a cheesy spy-movie parody.** No green Matrix terminal rain, no CRT scanlines, no unreadable tiny monospace headings, and no low-contrast neon glow.
- **NEVER ship horizontal page scroll** (`scrollWidth > innerWidth`) at `375px` or `1440px`.
- **NEVER decorate headings or cards with thick colored left borders (`border-left-width >= 3px`)** or tiny uppercase tracked eyebrow labels above `h1` / `h2`.
- **NEVER indicate active folder tabs or nav buttons with a bottom or left accent bar.** Use solid background fills that merge cleanly into the active sheet.
- **NEVER use inline "Click again to delete" buttons.** Always confirm dossier shredding with a native `<dialog>` (`Cancel` autofocused, Esc and backdrop dismiss).
- **NEVER build the macOS capture app in Electron.** Use native Swift (`ScreenCaptureKit` + `AVAudioEngine`).

## Copy & Hygiene Refusals
- **NEVER use AI buzzwords** in rendered UI or generated summaries (`seamless`, `powerful`, `unlock`, `supercharge`, `elevate`, `effortless`, `game-changing`, `revolutionary`, `delve`, `tapestry`, `vibrant`, `streamline`).
- **NEVER invent facts, action items, or quotes** that were not spoken in the transcript.
- **NEVER use fake personal names or emails as prefilled input values** — pair visible `<label>` elements with plain generic hints.
