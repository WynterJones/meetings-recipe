# ADR 05 — Explicit Manual Record Trigger & Consent (No Surprise Auto-Recording)

## Status
Accepted

## Context
Several closed desktop AI notetakers — notably **Anarlog's** auto-recording gotcha — enabled automatic background call capture by default whenever a microphone or video-call app became active. Users discovered personal calls, sensitive HR/legal conversations, or unannounced client chats had been recorded without their explicit action or participant notice. Because a botless recorder has no visible bot in the Zoom or Meet roster, silent auto-recording is both a trust failure and a serious legal risk in two-party / all-party consent jurisdictions.

## Decision
Lock recording initiation to **explicit user action**:
1. Default `capture.triggerPolicy` is **`manual-only`**. The menu-bar app never starts recording on its own when a call opens.
2. An optional opt-in **`prompt-before-record`** mode may detect an active conferencing app and show a quiet non-recording prompt pill (*"Zoom call active — Start recording?"*), but zero audio bytes are captured unless the user explicitly clicks **Start Recording**.
3. Silent background auto-recording is explicitly excluded from the default recipe and flagged in `NEVER.md`.
4. While recording, an unmistakable status pill stays visible with a live elapsed timer and one-click **Cancel & Shred** that stops capture and wipes local scratch buffers with zero upload.
5. First-run onboarding displays a plain consent reminder to inform call participants before pressing Start.

## Consequences
- You might occasionally start recording 30 seconds into a call instead of at second 0 — a trivial trade-off compared to ever accidentally recording a private or non-consented conversation.
- Botless recording remains transparent, ethical, and strictly under the owner's thumb.
