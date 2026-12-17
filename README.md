# since-agent-rule
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-geminigeorge22-since-agent-rule-55ba92b9/badge.svg)](https://www.tensorblock.co/mcp/servers/github-geminigeorge22-since-agent-rule-55ba92b9)


One line to add to your coding agent's instruction file (AGENTS.md, CLAUDE.md or a Cursor rule) so the agent checks what changed in a dependency before it adds, upgrades or writes code against it.

FMF Since is a remote MCP server. It answers one question: what changed since a date, for the packages, runtimes and web features your code depends on? It covers releases, versions behind, deprecations, end of life, new security advisories with the fixed version, and the changelog lines to read before upgrading.

A docs tool gives you the docs; Since tells you whether you need to look.

## 1. The rule line

Copy this line into your AGENTS.md, CLAUDE.md or `.cursor/rules`:

```
Before adding, upgrading or writing code against a dependency, call the `since` MCP tool `whats_new_free` with the package and the version in use (for example `npm:react@18.2.0`, `pypi:httpx@0.24.1`, `runtime:nodejs@20`). If it reports a major version behind, a deprecation, an end of life or a new advisory, read the notes before writing code. Pass `next_since` from the last answer as `since`.
```

## 2. Install, Claude Code

```
claude mcp add --transport http since https://since.fmf-x402.workers.dev/mcp
```

## 3. Install, Cursor (`.cursor/mcp.json`)

```
{ "mcpServers": { "since": { "url": "https://since.fmf-x402.workers.dev/mcp" } } }
```

With a prepaid key, both take a header `X-API-Key: fmf_...` (Claude Code: `--header "X-API-Key: fmf_..."`; Cursor: a `"headers"` object).

## 4. Try it with no setup

```
curl "https://since.fmf-x402.workers.dev/v1/since/free?watch=npm:react@18.2.0,pypi:httpx@0.24.1,runtime:nodejs@20&since=90d"
```

## Ready files in this repo

- [AGENTS.md](AGENTS.md)
- [CLAUDE.md](CLAUDE.md)
- [.cursor/rules/since.mdc](.cursor/rules/since.mdc)

Copy the one that matches your agent into your project.

## Prices

- The free tool `whats_new_free` is free (3 items, headlines, no key).
- Single routes: $0.005 a call.
- Watchlist: $0.01 a call.
- Lockfile: $0.02 a call.
- The first paid call is free.

No account; the caller keeps its own cursor.

## Disclosure

Made by FMF Tools, the makers of Since.

## Contact

fmf-tools@agentmail.to

## License

MIT
