# Phase 2 — Classified Dossier UI & Action Split

> **Goal:** Make opening the vault after a call calm, fast, and genuinely enjoyable — warm archival manila dossier sheets on a dark tactical desk, angled folder tabs, clear **My Action Items vs. Their Action Items**, speaker renaming, and native `<dialog>` shred confirmations.

---

## Scope

1. **Dossier Index (`/dossiers`):**
   - Top status strip: ready briefings count, queued/processing count, open **My Action Items** count, audio-purged count, and worker online badge.
   - Instant search bar (full-text search across titles, summaries, spoken transcripts, tags, and mapped participants) + status filter pills.
   - Clean drag-and-drop audio upload `<dialog>` (`title`, `classification`, file picker with audio/video accept filter).
2. **Single Dossier View (`/dossiers/:id`):**
   - Warm archival manila paper sheet (`#F5EFE2`) on the `#0E1116` tactical desk following `spec/DESIGN_SYSTEM.md`.
   - Header metadata: `FILE // MTG-0001` in tabular monospace, crisp `Barlow Condensed` / `Plus Jakarta Sans` title, date, duration, participants, and tilted rubber-ink stamps (`DEBRIEFED`, `AUDIO PURGED`, classification).
   - Real angled manila folder tabs (`role="tablist"` with solid active sheet fill, zero bottom accent bars, full `ArrowLeft`/`ArrowRight` keyboard navigation):
     - **`Briefing`**: Executive Summary, Timestamped Decisions, Open Questions.
     - **`Action Items`**: Two-column split (**My Action Items** on left, **Their Action Items** on right), interactive checkboxes (`44px` hit target), priority tags, due hints, and inline add-item form.
     - **`Hidden Signals`**: Categorized observations (`subtext`, `risk`, `opportunity`, `open_loop`, `quote`) with verbatim transcript excerpts and timestamps.
     - **`Transcript`**: Chronological speaker-labeled lines with timestamps and a clean **Rename Speaker** control that propagates across the dossier and action items.
   - Top action buttons: **Copy Follow-Up Draft** (if `followup-drafts` enabled), **Export Markdown**, manual **Purge Audio** (when pending/failed), and **Shred Dossier** opening a native `<dialog>` with `Cancel` autofocused.
3. **Cross-Meeting Action Queue (`/actions`):**
   - Tabbed view defaulting to open **My Action Items**, with tabs for **Their Action Items** (waiting on others) and **Completed**.

---

## Exit Gate (Must All Pass Before Phase 3)

Verify against `acceptance/scenarios.yaml` (`P2`) and `NEVER.md`:
- [ ] `AC-P2-01`: Switching across `Briefing`, `Action Items`, `Hidden Signals`, and `Transcript` works via clicks and keyboard arrows with valid `aria-selected` states.
- [ ] `AC-P2-02`: Toggling an action item and renaming a raw speaker (`Guest` -> `Sam`) persists across page reload and updates both transcript and action items.
- [ ] `AC-P2-03`: Clicking `Shred Dossier` opens a native `<dialog>` with `Cancel` autofocused; confirming permanently deletes the meeting and action items.
- [ ] `AC-P2-04`: Desktop (`1440×900`) and mobile (`375×812`) pass zero horizontal overflow, `>= 4.5:1` contrast, and zero console/network errors.

Update `.recipe/lock.yaml` (`phases.P2: passed`) before starting Phase 3.
