# What Is an Open Recipe?

**Not open source. Open recipe.**

Traditional open-source software hands you one author's finished codebase and asks you to live inside their exact stack, auth provider, storage driver, and hosting setup.

An **Open Recipe** ships **zero lines of application source code**. Instead, it ships the complete, battle-tested architectural blueprint of a real personal application — distilled into:

1. **The Living Intent Stack (`IKIGAI.md`, `VERIFY.md`, `NEVER.md`)** — three 1-screen files at the root settling *why* the software exists ([ikigai.wynter.ai](https://ikigai.wynter.ai)), *what observable laws prove it works* ([verify.wynter.ai](https://verify.wynter.ai)), and *what privacy, consent, and visual anti-patterns it refuses* ([never.wynter.ai](https://never.wynter.ai)).
2. **An Agent Entry Point (`AGENTS.md`)** — exact reading order, execution rules, and hard invariants.
3. **An Interactive Interview (`interview/`)** — auto-detects the builder's environment, confirms their own intent stack, asks at most 7 high-leverage questions, and generates a validated `.recipe/lock.yaml` tailored to their stack, capture method, speech model, LLM, auth, and retention settings.
4. **Curated Profiles (`profiles/`)** — sensible starting combinations from a 100% local Mac setup to a self-hosted dossier vault with a remote capture workflow.
5. **A Strict Normative Spec (`spec/` & `decisions/`)** — principles, architecture, dossier data model, design system tokens, strict zero-audio-retention & explicit-consent rules, REST + `/mcp` contracts, and short ADRs explaining *why* non-obvious choices exist.
6. **Phased Vertical Slices (`phases/` & `modules/`)** — bounded build stages and opt-in modules so an AI coding agent builds a real, verified system in one session before layering extras.
7. **Black-Box Acceptance Criteria (`acceptance/`)** — declarative scenarios and synthetic transcripts that prove zero-audio-retention, action-item splitting, and `/mcp` search actually work.

## Why Build Software This Way?

- **You own 100% of the code.** Your AI builds your version in your preferred stack (Rails, Node, Go, or Python), wired to your local transcription engine and auth method, with zero SaaS lock-in.
- **Zero surprise privacy traps.** You control the recording trigger, the audio purge step, and where every word of your transcripts lives.
- **Knowledge travels cleaner than code.** Code carries one person's private domains, credentials, and machine quirks. An Open Recipe strips all of that out and shares only the architecture and design craft that actually work.

---

*[Open Recipe](https://openrecipe.wynter.ai) is a format for sharing personal, agent-buildable software blueprints created by [Wynter Jones](https://wynter.ai). See the explainer page at [meetingnotes.wynter.ai](https://meetingnotes.wynter.ai).*
