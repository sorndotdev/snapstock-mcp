# Snapstock MCP server

[Snapstock](https://snapstock.app) dividend safety data for AI agents (Claude, ChatGPT, Cursor and any MCP client). Scores, SEC-filed dividend history, red flags and similar ETFs for US dividend stocks, REITs and ETFs.

- Remote server, Streamable HTTP: `https://snapstock.app/mcp`
- Needs a free Snapstock key. Create an account, then copy your key from your [account profile](https://snapstock.app/dashboard/profile) (Google Sheets section). It is the same key the Google Sheets add-on uses.
- Every result links back to the Snapstock dossier for that symbol.
- Registry name: `app.snapstock/mcp`

This repository is the public home for the server's documentation and registry metadata. The server itself runs inside Snapstock, so there is nothing to install or build here.

## Install

Claude Code:

```bash
claude mcp add --transport http snapstock https://snapstock.app/mcp --header "Authorization: Bearer YOUR_KEY"
```

Claude Desktop (`claude_desktop_config.json`), then restart the app:

```json
{
  "mcpServers": {
    "snapstock": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://snapstock.app/mcp",
               "--header", "Authorization: Bearer YOUR_KEY"]
    }
  }
}
```

Any other client: point it at `https://snapstock.app/mcp` over Streamable HTTP and send `Authorization: Bearer YOUR_KEY`.

## Tools

| Tool | Returns |
| --- | --- |
| `get_snapscore` | Score (0 to 10), five pillars, the formula, and the inputs behind each pillar with their source labels. |
| `dividend_history` | Dividends per share by fiscal year as filed with the SEC, with form, accession number and filing link. Free keys get the latest fiscal year, Premium keys the full history. |
| `red_flags_summary` | Red flag count. Premium keys also get each flag. |
| `compare` | 2 to 5 symbols side by side: score, payout ratio and its basis, dividend growth streak, red flag count. |
| `similar_etfs` | ETFs with the most similar holdings, UCITS look-alikes flagged. |

## Source labels

Each input of a Snapscore pillar carries the kind of source it comes from:

- `SEC filing`: taken from a company filing.
- `market data`: depends on market prices or other market data.
- `derived by Snapstock`: computed by Snapstock from other inputs.

An input can carry more than one label when the periods behind it differ. For funds, the score is weighted from the scores of the fund's holdings.

## Limits

Free keys get the same limits as the Google Sheets add-on (500 calls a day). Premium keys get the Premium limits. Calls without a key are refused.

## Retired: the offline bundle (v0.1.0)

Earlier, this repository shipped an offline stdio bundle with a frozen snapshot of the data (2026-11-15). It is retired. A static snapshot goes stale and it could not carry source labels, key-based limits or links to current filings. Use the remote server above. The old registry entry `io.github.sorndotdev/snapstock-mcp` is deprecated in favor of `app.snapstock/mcp`.

Research aid, not investment advice. Method: https://learn.snapstock.app/methodology/
