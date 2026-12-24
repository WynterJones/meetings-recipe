# Phase 4 — Private `/mcp` Endpoint for AI Agents

> **Goal:** Let Claude Code, Codex, Antigravity, and ChatGPT search your private meeting vault, inspect split action items, and draft clean follow-up emails directly over an authenticated `/mcp` endpoint.

*(Skip cleanly and set `phases.P4: skipped` only if `mcp-server` was explicitly omitted in `.recipe/lock.yaml`.)*

---

## Scope

Follow `spec/API_AND_MCP.md`, `spec/contracts/mcp-tools.json`, and `modules/mcp-server.md`:

1. **Streamable HTTP `/mcp` Endpoint (plus optional `stdio` wrapper for local-only):**
   - Implements JSON-RPC 2.0 `initialize`, `ping`, `tools/list`, and `tools/call` on `POST /mcp` (`405 Method Not Allowed` on `GET /mcp`).
   - Protected by constant-time Bearer token comparison (returns HTTP `401` on missing/invalid tokens; never fails open).
2. **5 Core Tools + 3 Helper Tools:**
   - `list_meetings` — recent summaries, My vs. Their open counts, `audio_purged` status.
   - `get_meeting` — full briefing, decisions, split action items, open questions, hidden signals, speaker-mapped transcript.
   - `search_meetings` — full-text search across spoken transcripts, titles, summaries, tags, and mapped participants.
   - `list_action_items` — defaults to `owner_type: "mine", completed: false` across all meetings.
   - `export_followup` — crisp email / Slack / Markdown recap excluding private `hidden_signals` by default (`include_hidden_signals: false`).
   - Helper mutations: `complete_action_item`, `rename_speaker`, `delete_meeting`.
3. **Optional Modules & Final `VERIFY.md` Pass:**
   - Implement any remaining opt-in modules recorded in `.recipe/lock.yaml` (`zoom-webhook.md`, `followup-drafts.md`).
   - Run every box in the user's `VERIFY.md` against the real running build and record any intentional deviations in `.recipe/decisions.md`.

---

## Exit Gate (Final Release Verification)

Verify against `acceptance/scenarios.yaml` (`P4`):
- [ ] `AC-P4-01`: Unauthenticated `POST /mcp` returns HTTP `401`; `GET /mcp` returns HTTP `405`.
- [ ] `AC-P4-02`: Authenticated `tools/list` exposes `list_meetings`, `get_meeting`, `search_meetings`, `list_action_items`, and `export_followup` matching `spec/contracts/mcp-tools.json`.
- [ ] `AC-P4-03`: Live `search_meetings` finds spoken terms inside transcripts, `list_action_items` splits `mine` vs. `theirs` accurately, and `export_followup` generates a clean recap without leaking `hidden_signals`.
- [ ] `AC-P4-04`: Every applicable box in `VERIFY.md` is verified against the real running app (never marked from code inspection alone).

Update `.recipe/lock.yaml` (`phases.P4: passed`).
