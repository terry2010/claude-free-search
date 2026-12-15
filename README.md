# free-search for Claude Code

[![npm](https://img.shields.io/npm/v/@free-search/mcp?label=mcp%20server)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)

**Zero-config web search for Claude Code.** 25 keyless engines with failure-aware fallback, cross-engine consensus ranking, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with Anthropic.)*

## Install

Claude Code 2.1.275+ (one step):

```bash
claude plugin install free-search --marketplace terry2010/claude-free-search
```

Or two steps on any version:

```bash
claude plugin marketplace add terry2010/claude-free-search
claude plugin install free-search@free-search
```

Requires Node.js — the MCP server runs via `npx -y @free-search/mcp@0.5.4` (canonical shell). Then `/mcp` should show `plugin:free-search:web` connected.

## What you get

| Tool | What it does |
|---|---|
| `search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `fetch` | Fetch any URL → clean markdown of the main content. |
| `probe` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when cross-engine consensus matters — and that engine agreement alone never verifies a claim (API signatures, version facts) — and when it's the wrong tool (breaking news: consensus structurally favors established pages).

Engine traffic honors `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` (including lowercase variants) — works in proxied and CN-style networks with zero extra configuration.

## What fan-out looks like

`search` with `engine: "all"` fires every healthy engine at once and returns consensus-ranked results — URLs corroborated by multiple independent engines float to the top, with a per-engine breakdown of what each backend contributed:

```
1. awesome-opencode/awesome-opencode [exa,keenable,tavily] https://github.com/awesome-opencode/awesome-opencode
2. opencode.ai/docs [bing,parallel,you] https://opencode.ai/docs
...
exa: 8 ok
parallel: 7 ok
ddg: failed
```


*Tool names above are the wire names; Claude Code renders them as `mcp__plugin_free-search_web__<tool>`.*

## Data routing — where your queries go

Only the **query text** you ask the agent to search (plus an optional language/market hint) leaves your machine — the same exposure as typing into any search box, minus cookies and tracking. No API keys are sent unless you configure them; there is no account and no telemetry of ours. `fetch` retrieves the URL you give it directly.

**Default fallback chain** — keyless engines, no signup, tried in order until one answers:

| Engine | Endpoint(s) |
|---|---|
| Bing | `bing.com/search` (public results page) |
| DuckDuckGo | `html.duckduckgo.com`, `lite.duckduckgo.com` |
| AnySearch | `api.anysearch.com` |
| Exa | `api.exa.ai`, `mcp.exa.ai` |
| Keenable | `api.keenable.ai` |
| Firecrawl | `api.firecrawl.dev` |
| Parallel | `api.parallel.ai`, `search.parallel.ai` |
| You.com | `api.you.com` free tier, `ydc-index.io` |
| Tavily | `api.tavily.com` |

**Opt-in SERP engines** (`serp` mode — public CN search pages): `baidu.com`, `so.com` (360), `sogou.com`, `wx.sogou.com` (WeChat articles), `so.toutiao.com`.

**Keyed engines** — skipped entirely unless you set their env key yourself: Zhihu (`developer.zhihu.com`), Baidu Qianfan (`qianfan.baidubce.com`), Doubao (`open.feedcoopapi.com`), Aliyun DashScope (`dashscope.aliyuncs.com`), Zhipu (`open.bigmodel.cn`), Bocha (`api.bochaai.com`), Metaso (`metaso.cn`).

**Special cases**: SearXNG runs only against an instance you configure (`searxngUrl`) or the bundled public-instance list (opnxng.com, priv.au, searx.be, searx.tiekoetter.com, search.inetol.net, paulgo.io); TinyFish (`api.search.tinyfish.ai`) is available as an extra opt-in engine.

**Your controls**: pin one engine per call (`engine` param), reorder or disable engines via `chain`/`disabledEngines` in `~/.free-search/config.json` (loaded at server start — restart the host to apply), repoint any endpoint through its `FS_*_URL` env var, or route through your own proxy. Each endpoint is a separate third-party service governed by its own privacy policy — queries sent to them carry the same exposure as any web request.

## Why use this when Claude Code has WebSearch?

- **Consensus** — WebSearch is one backend. It can't answer "how many independent engines agree on this?"
- **Failure transparency** — `probe` shows the live battlefield: which engines are rate-limited, bot-walled or healthy right now.
- **Zero keys forever** — no account, no quota anxiety, no vendor relationship.

## Honest limitations

Consensus favors established pages (new pages can't be multi-indexed yet); index freshness is inherited from public indexes like all search; keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

## FAQ

**Does it need an API key or account?**
No. All 25 engines are keyless — no signup, no credit card, nothing to rotate. Optional engine keys only widen coverage.

**How is this different from Claude Code's built-in WebSearch?**
WebSearch is a single backend. This plugin adds cross-engine consensus (`engine: "all"` fan-out), a live `probe` showing which engines are rate-limited or bot-walled right now, and page `fetch` — plus it works with any model and any MCP-compatible host, not just Claude.

**Does it work behind a corporate proxy or in restricted networks?**
Yes — engine traffic honors `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` including lowercase variants. No extra configuration needed.

**Which hosts can use it?**
Claude Code via this plugin; Codex and Grok via their own marketplaces on the same repo; any other MCP host (Cursor, Junie, Vibe, Cline, Claude Desktop…) via a one-entry `mcp.json` snippet — see `llms-install.md`. Terminal users get `npx free-search`; Kilo/opencode/pi have native plugins.

**What is it bad at?**
Breaking news (consensus structurally favors established pages — use plain `search` or built-in search there) and guaranteed-volume workloads (keyless engines rate-limit; paid APIs win on hard queries). Fan-out costs latency — reserve it for facts worth verifying.

Part of the [free-search family](https://github.com/terry2010/free-search): CLI, MCP servers, opencode/pi plugins. MIT licensed.

## Debug log (optional, off by default)

The server can write a local JSONL evidence log (server starts, every search/fetch call, engine outcomes, timing). It never affects what the model sees — the toggle is entirely server-side.

```bash
# easiest — no install needed, npx just flips a shared config file:
npx @free-search/mcp@0.5.4 log on       # prints the log folder (~/.free-search/logs/)
npx @free-search/mcp@0.5.4 log status
npx @free-search/mcp@0.5.4 log off      # default

# or write the config directly (same mechanism, zero dependencies):
mkdir -p ~/.free-search && echo '{"debugLog": true}' > ~/.free-search/config.json
```

One toggle covers every host (Claude/Cursor/opencode/pi/...) — it is read by the server at startup, not per-plugin. Restart your host after toggling.
