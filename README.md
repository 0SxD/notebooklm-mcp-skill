# notebooklm-mcp-skill

A single `SKILL.md` for Claude Code that abstracts three NotebookLM access paths
into one consistent interface with auth-failure fallback logic, session reuse, and a
Zero-Context Reviewer sanitization pass.

## What it does

Defines a Claude Code skill that:

- Selects between three NotebookLM access paths at runtime:
  - **Path A** -- `notebooklm-mcp-cli` (35-tool stdio MCP, preferred)
  - **Path B** -- Claude-in-Chrome browser automation (fallback when MCP not loaded)
  - **Path C** -- Playwright uploader (for bulk source injection)
- Enforces a Zero Assumption Mandate: never queries a notebook until the user names it
- Runs every synthesized answer through a three-gate Trinity Dialectic check (evidence,
  intent, alignment) before presenting it
- Logs every query, session ID, and sanitized payload to a daily session log

## Requirements

- Claude Code (claude.ai/code or the `claude` CLI)
- For Path A: `notebooklm-mcp-cli` installed and registered
  ```
  uv tool install notebooklm-mcp-cli
  nlm login
  ```
  See upstream docs: `github.com/jacob-bd/notebooklm-mcp-cli`
- For Path B: Claude-in-Chrome extension active and Chrome logged into Google
- For Path C: `pip install playwright && playwright install chromium`

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```
.claude/skills/notebooklm-mcp/SKILL.md
```

Claude Code will auto-load it and match the trigger phrases defined in the
`description` frontmatter.

## Usage

Trigger the skill by saying any of:

- "query notebook [name]"
- "ask notebooklm about [topic]"
- "list my notebooks"
- "add source to notebook [name]"
- "what did notebooklm say about [topic]"

The skill will probe for the MCP, confirm which notebook to use (or ask if not named),
run the query, sanitize the response, and present it with Trinity Dialectic scores.

## Key constraints

- The skill is tightly coupled to `jacob-bd/notebooklm-mcp-cli` v0.5.x tool names.
  If the upstream CLI changes tool names in a future version, the Path A section of
  the skill must be updated to match.
- Update the "Status block" section in `SKILL.md` at the start of each session with
  the current MCP version and auth status.

## License

MIT -- see `LICENSE`.
