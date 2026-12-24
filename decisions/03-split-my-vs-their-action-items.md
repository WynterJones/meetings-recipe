# ADR 03 — Split "My Action Items" From "Their Action Items"

## Status
Accepted

## Context
Generic AI meeting summaries dump every follow-up into one undifferentiated bulleted list ("Action Items"). When a solo founder or operator runs four calls a day, scanning twenty mixed bullets to remember what *they* personally promised to send — versus what a client or partner owes *them* — takes almost as much mental effort as taking notes by hand.

## Decision
Make the **`mine` vs. `theirs`** ownership split a first-class data invariant across the entire stack:
- `action_items.owner_type` is strictly constrained to `'mine'` or `'theirs'` (indexed with `completed`).
- The LLM briefing contract (`spec/contracts/meeting-briefing.schema.json`) requires separating the owner's commitments (`owner_type: "mine"`) from counterparty commitments (`owner_type: "theirs"`, tagged with their name).
- The Classified Dossier UI renders **My Action Items** and **Their Action Items** in distinct side-by-side panels (and provides a cross-meeting `/actions` queue defaulting to `mine`).
- `/mcp` `list_action_items` defaults to `owner_type: "mine", completed: false`, and `export_followup` cleanly splits *"What I'm sending"* from *"What I'm waiting on from you"*.

## Consequences
- Dual-track Mac capture (Channel 0 = Owner, Channel 1 = Guest) makes ownership attribution dramatically more reliable than single-channel mono recordings.
- Turning calls into morning execution takes one glance instead of re-reading paragraphs.
