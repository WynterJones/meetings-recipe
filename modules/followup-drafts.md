# Module: Follow-Up Email & Recap Drafts (`followup-drafts`)

## Purpose
Generate crisp, plain-English follow-up emails, Slack recaps, or Markdown notes directly from a finished dossier — saving 10 minutes after every call while guaranteeing private `hidden_signals` (internal subtext, risks, negotiation leverage) never accidentally leak to an external recipient.

## Rendering Rules (Pure Core, Deterministic)
1. **Default Safe Boundary (`include_hidden_signals: false`):**
   - Include ONLY: meeting title/date, concise 2–3 sentence recap from `executive_summary`, confirmed `decisions`, split **What I'm Handling** (`owner_type: "mine"`) and **What We're Waiting On From You** (`owner_type: "theirs"`), and unresolved `open_questions`.
   - NEVER include `hidden_signals` (`subtext`, `risk`, `opportunity`, `open_loop`) unless the owner explicitly toggles an internal-only Markdown export (`include_hidden_signals: true`).
2. **Three Output Formats:**
   - `email`: Subject line (`Recap & next steps — <title>`) + short scannable plain-text email ready to paste into Gmail, Fastmail, or Apple Mail.
   - `slack`: Compact bullet list with bold headings and crisp action checkboxes.
   - `markdown`: Archival `.md` download with dossier metadata (`code`, `recorded_at`, `participants`, `audio_purged_at`), decisions, split actions, and optional transcript/signals.
3. **Plain Builder Tone:**
   - Zero robotic filler (*"Hope this email finds you well"*, *"Per our synergistic discussion"*). Open directly with the recap and next steps.
4. **Accessible Everywhere:**
   - Exposed both as a one-click **Copy Follow-Up** button in the dossier UI and via the `/mcp` `export_followup` tool.
