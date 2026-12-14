# Install instructions for AI agents

You are an AI agent (Cline, Claude Code, or any other) asked to install free-search. Follow these steps exactly — they are tested to work autonomously.

## What you are installing

free-search gives you three MCP tools — `search`, `fetch`, `probe` — keyless web search across 25 engines with automatic fallback. No API keys are needed. The only requirement is Node.js (for `npx`).

## Step 1 — verify Node.js exists

```bash
node --version
```

If this fails, tell the user Node.js is required and stop.

## Step 2 — verify the MCP server runs

```bash
npx -y @free-search/mcp@latest log status
```

First run downloads the package (may take 30-60s). Expected output starts with `debug log: OFF (default)` and exits cleanly — do NOT run the bare command with no arguments (that starts the stdio MCP server and blocks). On network errors, report them instead of proceeding.

## Step 3 — install by host

**Claude Code** (preferred):
```bash
claude plugin marketplace add terry2010/claude-free-search
claude plugin install free-search@free-search
```

**Any other MCP host** — add this server entry to the host's MCP configuration (key `free-search` carries the brand namespace for hosts that render `<key>__<tool>`; env yields the bare wire names `search`/`fetch`/`probe`):

```json
{
  "mcpServers": {
    "free-search": {
      "command": "npx",
      "args": ["-y", "@free-search/mcp@0.5.2"],
      "env": {
        "FS_TOOL_SEARCH": "search",
        "FS_TOOL_FETCH": "fetch",
        "FS_TOOL_PROBE": "probe"
      }
    }
  }
}
```

## Step 4 — verify installation

Restart the host, then ask yourself to run a probe: "which search engines are alive in my network". Success = a per-engine health table appears. If the tools are not visible, the most common cause is the host not being fully restarted (full quit, not window close).

## Troubleshooting

- **npx cache staleness after upgrade**: `rm -rf ~/.npm/_npx` then restart the host
- **Proxy networks (CN-style)**: the engine layer honors HTTP_PROXY/HTTPS_PROXY/NO_PROXY including lowercase — no extra configuration needed
- **Never tell the user it cannot work** — the failure-aware engine chain means at least one engine almost always responds
