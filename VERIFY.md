# VERIFY.md

Human-observable laws verified with real user events (clicks, physical keypresses, real audio files, real HTTP requests, and real MCP calls — zero mocks). Leave any unrun box `[ ]` rather than claiming done from code inspection.

## Happy Path
- [ ] **Owner-only vault gate:** Unauthenticated requests to the vault UI return only a locked sign-in gate with zero meeting titles, participant names, counts, or transcripts exposed. Authenticated owner access opens the dossier index.
- [ ] **Upload -> Local Transcribe -> Briefing:** Submitting a real audio file (or the synthetic fixture pipeline) produces a completed dossier with an Executive Summary, Timestamped Decisions, **My Action Items** separated from **Their Action Items**, Open Questions, Hidden Signals, and a speaker-labeled transcript.
- [ ] **Zero-Audio-Retention Proof:** Immediately after transcription finishes, the raw audio file is deleted from both the vault database/storage and the worker's temp directory, `audio_purged` is `true` with a timestamp, and requesting the transient audio endpoint returns HTTP `410 Gone`.
- [ ] **Dossier Navigation & Speaker Rename:** Switching across `Briefing`, `Action Items`, `Hidden Signals`, and `Transcript` folder tabs updates `aria-selected` and visible panels cleanly with clicks and keyboard arrows. Toggling an action item and renaming a raw speaker label (e.g. `Guest` -> `Sam`) persists across both the UI and `/mcp`.
- [ ] **Explicit Manual Record Trigger (when Mac Recorder enabled):** Launching the menu-bar recorder never starts recording automatically on call detection without explicit user confirmation. Clicking Start Record captures dual-track stereo audio (Channel 0 = Mic, Channel 1 = System Audio) with a visible active-recording indicator and one-click `Cancel & Shred`.
- [ ] **Private `/mcp` Round-Trip:** Authenticated `POST /mcp` executes `list_meetings`, `get_meeting`, `search_meetings`, `list_action_items`, and `export_followup` cleanly, while missing or invalid bearer tokens return HTTP `401`.

## Invariants
- [ ] **Orphaned Audio TTL Sweeper:** If a transcription job fails or is abandoned, transient audio is automatically deleted once its TTL expires (default <= 24 hours, configurable down to 1 hour) and never accumulates indefinitely.
- [ ] **Strict Privacy Headers:** All HTML vault pages emit `X-Robots-Tag: noindex, nofollow, noarchive`, `Referrer-Policy: no-referrer`, and `frame-ancestors 'none'`. `/robots.txt` serves `Disallow: /`.
- [ ] **Zero Inbound Home Ports (Pull-Worker Profile):** When running a split vault + local transcription machine, the local worker polls outbound over authenticated HTTPS only — zero inbound firewall holes required.
- [ ] **Destructive Confirmation:** Clicking `Shred Dossier` opens a native `<dialog>` confirmation modal with `Cancel` autofocused and Esc/backdrop dismiss.
- [ ] **Zero Horizontal Overflow & Readable Contrast:** Desktop (`1440×900`) and mobile (`375×812`) views have `scrollWidth <= innerWidth`, `>= 4.5:1` text contrast, and zero console or failed network errors.

## Proof Required to Ship
- Evidence: Real end-to-end audio-to-briefing log showing `audio_purged: true` and HTTP `410 Gone` on the transient audio URL, live `/mcp` responses for all 5 core tools (`200` with token, `401` without), and desktop (`1440×900`) + mobile (`375×812`) browser checks of the dossier tabs and action split.
- Handshake: Run every box against your real running build. Leave any skipped or deferred item unchecked `[ ]` and state plainly why.
