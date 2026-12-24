# Module: Private `/mcp` Server (`mcp-server`)

## Purpose
Turn your private meeting archive into live memory for Claude Code, Codex, Antigravity, ChatGPT, and custom automations — letting your agents recall past client promises, search transcripts, check your open action items, and draft follow-up recaps without manual copy-paste.

## Transports
- **Streamable HTTP (`POST /mcp`):** Stateless JSON-RPC 2.0 responses (no server-side session leaks), returning HTTP `405 Method Not Allowed` on `GET /mcp` and supporting CORS preflight if needed for browser MCP clients.
- **Local `stdio` Wrapper (Optional for `mac-local-private`):** Lightweight CLI bridge translating stdin/stdout JSON-RPC messages directly against the local SQLite database or localhost `/mcp` endpoint.

## Security Contract
- Constant-time Bearer token comparison (`Authorization: Bearer <MEETINGS_API_TOKEN>`).
- Missing or wrong token returns HTTP `401 Unauthorized` before parsing JSON-RPC methods.
- Fail-closed in production: refuse all requests when the token env var is unset or blank.
- Never expose raw transient audio over `/mcp`.

## Tool Set (`spec/contracts/mcp-tools.json`)
| Tool | Mutating? | Summary |
|---|---|---|
| `list_meetings` | No | Recent dossiers with executive summaries, My vs. Their open action counts, `audio_purged` flag |
| `get_meeting` | No | Full dossier by numeric ID or code (`MTG-0014`), including decisions, split actions, open questions, hidden signals, mapped transcript |
| `search_meetings` | No | Full-text search across spoken transcripts, titles, summaries, tags, and mapped participants |
| `list_action_items` | No | Cross-meeting commitments defaulting to `owner_type: "mine", completed: false` |
| `export_followup` | No | Ready-to-send email/Slack/Markdown recap stripping private `hidden_signals` by default |
| `complete_action_item` | Yes | Mark an action item done or reopen it |
| `rename_speaker` | Yes | Rename a raw speaker label across transcript and action items |
| `delete_meeting` | Yes | Permanently shred a dossier and its action items |

## Error Handling
- JSON parse failure -> JSON-RPC `-32700` (`400 Bad Request`).
- Unknown method -> JSON-RPC `-32601`.
- Missing meeting/item or invalid input -> JSON-RPC result with `isError: true` and a plain-English error message.
