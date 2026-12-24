# Design System — Calm Classified Dossier

A personal meeting vault should feel genuinely pleasant to open after a long day of calls — never like a cramped corporate CRM table and never like a dark-neon spy cliché.

## Aesthetic Direction
Inspired by the tactile clarity of a classic manila briefing folder laid cleanly on a dark desk, updated with crisp modern typography, generous breathing room, and effortless scan speed.

---

## Color Tokens

### Tactical Desk & Manila Dossier Palette (Default)
| Token | Hex | Role | Contrast Notes |
|---|---|---|---|
| `--desk-bg` | `#0E1116` | Outer viewport desk surface | Primary dark canvas |
| `--desk-surface` | `#161B22` | Structural header / rail / summary bar | Subtle elevation over `--desk-bg` |
| `--desk-border` | `#262D38` | Crisp hairline borders between zones | Clean zone separation |
| `--desk-ink` | `#F4F1EA` | Primary light ink on dark desk | `16.7:1` on `#0E1116` |
| `--desk-muted` | `#B2BAC6` | Secondary metadata on dark desk | `9.4:1` on `#0E1116` |
| `--paper-bg` | `#F5EFE2` | Primary dossier reading sheet (warm archival manila) | Primary light reading surface |
| `--paper-tab` | `#E6DCC6` | Inactive folder tabs & recessed callout surface | Clear tonal separation from `#F5EFE2` |
| `--paper-border` | `#CFC2A8` | Hairlines & subtle dossier rules | Crisp paper rules |
| `--paper-ink` | `#15181E` | High-contrast body & heading ink on paper | `14.8:1` on `#F5EFE2` |
| `--paper-muted` | `#4A5260` | Secondary labels & metadata on paper | `6.7:1` on `#F5EFE2` |
| `--accent-brass` | `#C8962E` | Primary CTA fills & active brass highlights | Pair with `#111318` ink (`6.8:1`) |
| `--accent-brass-bright` | `#E2B24A` | Brass text/links on dark `#0E1116` desk | `9.3:1` on `#0E1116` |
| `--stamp-crimson` | `#A91F26` | Rubber stamps (`CLASSIFIED`, `EYES ONLY`) & danger actions | `6.0:1` on `#F5EFE2` |
| `--stamp-green` | `#17603E` | `DEBRIEFED` stamp & completed action checks | `6.6:1` on `#F5EFE2` |
| `--stamp-slate` | `#344256` | `AUDIO PURGED` receipt stamp | `8.7:1` on `#F5EFE2` |

### Optional Light Mode (`prefers-color-scheme: light` or user toggle)
When running in full light desk mode, keep the warm archival paper (`#F5EFE2`) elevated over a cool stone desk (`#EAE6DC`, hairline `#D2CBB9`, primary ink `#15181E`) so the manila dossier still sits distinctly off the canvas.

---

## Typography
- **Display & Section Headings:** `Barlow Condensed` (700/800) paired with `Plus Jakarta Sans` (700/800). Never set headings or card titles in monospace. Apply `text-wrap: balance` on all `h1`, `h2`, and subheadlines.
- **Body, Summaries & Transcripts:** `Plus Jakarta Sans` (`16px` base, `1.65` line-height, `66ch–72ch` max measure for effortless long-call reading).
- **Codes & Timestamps ONLY:** `JetBrains Mono` with `font-variant-numeric: tabular-nums` strictly for file codes (`MTG-0014`), durations (`24m 18s`), and timestamps (`04:18`).

---

## Signature UI Patterns

1. **Real Angled Manila Folder Tabs (`role="tablist"`):**
   - Tabs sit directly atop the manila dossier sheet: `Briefing`, `Action Items`, `Hidden Signals`, and `Transcript`.
   - The selected tab uses a **solid `#F5EFE2` fill** that merges seamlessly into the sheet below with zero bottom divider — never indicate active tabs with a colored underline or bottom accent bar.
   - Support full ARIA tab semantics (`aria-selected`, `aria-controls`, `ArrowLeft`/`ArrowRight` keyboard switching).
2. **Two-Column Action Split (`My Action Items` vs. `Their Action Items`):**
   - On desktop (`>= 768px`), display **My Action Items** on the left and **Their Action Items** on the right inside clean full-bordered paper surfaces (zero thick colored left accent bars).
   - Every item has a `44px` minimum tap target checkbox, owner pill, due hint, and priority tag.
3. **Authentic Rubber-Ink Stamps:**
   - Slightly tilted (`-4deg`), crisp double-border ink stamps (`DEBRIEFED`, `AUDIO PURGED`, `CLASSIFIED`) tucked in the dossier corner — never overlapping readable copy.
4. **Native `<dialog>` Modals:**
   - Upload audio modal and `Shred Dossier` confirmation dialog use native HTML `<dialog>` via `.showModal()`.
   - Destructive confirmation modals always autofocus `Cancel` and support `Esc` and backdrop dismissal.
5. **Tactile Controls & Restraint:**
   - Minimum `44px` height on inputs and buttons (`white-space: nowrap` on button labels).
   - Subtle single-hue tonal shading on primary brass buttons; hover shifts brightness/color only, with gentle press feedback on `:active`.
   - Floating status toasts appear top-center (`#111114` background, `#FFFFFF` text, auto-dismiss after ~4.5s with explicit close button).
