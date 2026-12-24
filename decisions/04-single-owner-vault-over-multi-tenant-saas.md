# ADR 04 — Single-Owner Vault Over Multi-Tenant SaaS

## Status
Accepted

## Context
Multi-tenant SaaS architectures pull in massive accidental complexity: organizations, invitation flows, role-based access tables, public share links, seat billing, and cross-tenant data leak risks. For a personal meeting vault holding candid client notes, private subtext observations, and strategic discussions, multi-tenancy actively degrades both simplicity and privacy.

## Decision
Design the vault strictly as a **single-owner private archive**:
- Web access locks behind one owner identity (`localhost-only` binding on `127.0.0.1`, single-owner email magic link, or OIDC + PKCE with an explicit single-owner allowlist).
- Zero public share URLs (`/share/:slug` is prohibited). If you want to share notes with someone from a call, use `export_followup` (which automatically strips private `hidden_signals`) and send it through your own email or Slack.
- Emit `X-Robots-Tag: noindex, nofollow, noarchive` on every HTML response and `Disallow: /` in `/robots.txt`.
- Programmatic API and `/mcp` access uses a single owner Bearer token verified with constant-time comparison.

## Consequences
- The entire database fits in four small tables with zero tenant-scoping bugs possible.
- You can freely capture candid private signals (`subtext`, `risk`, `opportunity`) without worrying that a stray share link or team permission change will expose them.
