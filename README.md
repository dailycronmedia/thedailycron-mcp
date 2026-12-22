# The Daily Cron MCP server

[![The Daily Cron MCP connector](https://glama.ai/mcp/connectors/com.thedailycron/news/badges/score.svg)](https://glama.ai/mcp/connectors/com.thedailycron/news)

French crypto, bitcoin and AI news from [The Daily Cron](https://thedailycron.com), available to any MCP client. The server is hosted: there is nothing to install, no account and no API key.

```
https://thedailycron.com/mcp
```

Full guide with one-click install links: [thedailycron.com/en/mcp](https://thedailycron.com/en/mcp/) (French version: [thedailycron.com/mcp](https://thedailycron.com/mcp/)).

## Tools

| Tool | What it returns |
| --- | --- |
| `latest_news` | Latest articles, newest first, with summary, section and link. Can be filtered by section. |
| `search_articles` | Full-text search across titles, summaries and article bodies. |
| `get_article` | The full text of one article: title, date, section, summary, body and sources. |
| `daily_brief` | The @daily brief: the news of the last hours, grouped by section. |
| `get_affaire` | Ongoing stories followed by the newsroom (a crash, a trial, a bankruptcy) with their timeline. |
| `crypto_markets` | Top 10 cryptocurrencies by market cap, biggest gainers and losers over 24 hours. |
| `asset_news` | For a top 100 cryptocurrency: price, 24 h change and the latest related articles. |
| `tech_agenda` | Upcoming tech trade shows and conferences (CES, Black Hat, VivaTech…). |
| `latest_videos` | Latest videos picked by the newsroom. |

Results are in French, like the articles. Your assistant translates them when it answers. Every answer links to the original article so it can be checked.

## Install

**Claude Code**

```bash
claude mcp add --transport http --scope user thedailycron https://thedailycron.com/mcp
```

**Codex CLI**

```bash
codex mcp add thedailycron --url https://thedailycron.com/mcp
```

**Gemini CLI**

```bash
gemini mcp add --transport http --scope user thedailycron https://thedailycron.com/mcp
```

**Cursor, VS Code and other clients that read `mcp.json`**

```json
{
  "mcpServers": {
    "thedailycron": {
      "url": "https://thedailycron.com/mcp"
    }
  }
}
```

**Claude.ai and ChatGPT**: add `https://thedailycron.com/mcp` as a custom connector in the settings.

## Try it without installing anything

```bash
curl https://thedailycron.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Technical details

- Transport: stateless Streamable HTTP, JSON-RPC 2.0 messages sent with POST. No `initialize` needed with `2026-07-28`; older clients can still use the handshake at the same address.
- Protocol versions: `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26` and `2024-11-05`.
- Authentication: none.
- Errors: a missing or invalid argument comes back with `isError: true` and the name of the field.
- Rate limit: five requests per second per IP address, with some leeway for bursts (HTTP 429 beyond).
- Official MCP Registry: [`com.thedailycron/news`](https://registry.modelcontextprotocol.io/). The registry manifest is in [`server.json`](server.json).

The server code runs on The Daily Cron's own infrastructure and is not published here. This repository documents the public endpoint.

## About The Daily Cron

[The Daily Cron](https://thedailycron.com) is an independent French news site. Its newsroom covers [crypto and bitcoin news](https://thedailycron.com/crypto/), [AI and tech news](https://thedailycron.com/technologies/), cybersecurity and the digital economy, and cites the source of every story. Follow it on [X](https://x.com/dailycronmedia), [Bluesky](https://bsky.app/profile/thedailycron.com), [Mastodon](https://mastodon.social/@thedailycron) and [Telegram](https://t.me/thedailycron).

Bugs and ideas: [open an issue](../../issues) or write to contact@thedailycron.com.
