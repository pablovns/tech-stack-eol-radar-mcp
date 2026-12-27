# `tech-stack-eol-radar` — Remote MCP Server & n8n Automation Kit

Open-source configuration, n8n workflow template, and integration guide for **Tech Stack End-of-Life (EOL) & Security Radar (API + MCP)** — a lightweight HTTP/JSON actor hosted serverless on Apify with Pay-Per-Event billing and zero Playwright overhead.

- **Apify Store:** https://apify.com/pablovns/tech-stack-eol-radar
- **Actor ID:** `c7ReeicNC7gFMT8m0` (`pablovns/tech-stack-eol-radar`)
- **Remote MCP Endpoint:** `https://pablovns--tech-stack-eol-radar.apify.actor/mcp`

Track End-of-Life (EOL) dates, active support windows, security risks, and recommended upgrade targets for 350+ runtimes, databases, OS images, and frameworks (`nodejs`, `python`, `postgresql`, `ubuntu`, `redis`, `kubernetes`, `java`, etc.) directly from **endoflife.date API v1** — built for **SOC2 / ISO 27001 / PCI-DSS** compliance workflows and AI coding agents.

---

## Features

- **Dual-Mode (Batch + Standby MCP):** One codebase powering scheduled n8n runs (`run-sync-get-dataset-items`) and real-time Streamable HTTP MCP calls (`/mcp`).
- **Auto-Detection & Explicit Lists:** Pass an explicit `stacks` array (`[{ "product": "nodejs", "cycle": "18" }]`) or raw `manifestText` + `manifestType` (`Dockerfile`, `package.json`, `.nvmrc`, `pyproject.toml`).
- **Compliance-Ready Risk Tiers:** Normalizes every item into `SAFE`, `WARNING_90D`, `WARNING_30D`, `EOL_EXPIRED`, or `UNKNOWN` with `daysUntilEol`, `latestPatch`, and `recommendedUpgradeLabel`.
- **100% HTTP/JSON (Zero Headless Browser):** Fast, predictable latency and minimal compute cost.
- **Fair Pay-Per-Event Pricing:** No charge on errors or unknown items in Batch mode.

---

## Quick Start — Remote MCP Server

**MCP Endpoint:** `https://pablovns--tech-stack-eol-radar.apify.actor/mcp`  
**MCP Tool Name:** `check_stack_eol`  
**Health Check:** `GET https://pablovns--tech-stack-eol-radar.apify.actor/health`

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "tech-stack-eol-radar": {
      "url": "https://pablovns--tech-stack-eol-radar.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "tech-stack-eol-radar": {
      "url": "https://pablovns--tech-stack-eol-radar.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### n8n MCP Client Tool Node

1. Add an **MCP Client Tool** node inside your AI Agent workflow.
2. Set **Transport** to `HTTP Streamable`.
3. Set **Endpoint** to `https://pablovns--tech-stack-eol-radar.apify.actor/mcp`.
4. Add **HTTP Header Auth** with `Authorization: Bearer <YOUR_APIFY_API_TOKEN>`.
5. Select tool `check_stack_eol`.

---

## API Input & Output Schema

### Input JSON

```json
{
  "stacks": [
    { "product": "nodejs", "cycle": "18" },
    { "product": "postgresql", "cycle": "13" },
    { "product": "python", "cycle": "3.9" },
    { "product": "ubuntu", "cycle": "20.04" }
  ],
  "warningDays": 90,
  "criticalDays": 30,
  "includeUnknown": true
}
```

*(Also accepts `manifestText` + `manifestType` for raw `Dockerfile`, `package.json`, `.nvmrc`, or `pyproject.toml` scanning.)*

### Output Item JSON

```json
{
  "product": "nodejs",
  "label": "Node.js",
  "cycle": "18",
  "found": true,
  "status": "EOL_EXPIRED",
  "complianceRisk": "CRITICAL",
  "isLts": true,
  "isMaintained": true,
  "isEol": true,
  "eolDate": "2025-04-30",
  "eoasDate": "2023-10-18",
  "daysUntilEol": -606,
  "latestPatch": "18.20.8",
  "latestReleaseDate": "2025-03-27",
  "recommendedUpgradeCycle": "26",
  "recommendedUpgradeLabel": "26 (LTS)",
  "sourceUrl": "https://endoflife.date/api/v1/products/nodejs",
  "checkedAt": "2026-12-27T16:34:08.409Z"
}
```

---

## Transparent Pay-Per-Event Pricing

| Event | Mode | Base Price (USD) | Billing Protection |
|---|---|---:|---|
| `stack-item-checked` | Batch API / n8n HTTP node | `$0.005` / valid item (tier discounts on paid plans) | Zero charge on errors or `UNKNOWN` items |
| `mcp-tool-call` | Remote MCP (`/mcp`) | `$0.01` / successful call (tier discounts on paid plans) | Charged only on successful tool response |

Example: checking a 20-item production stack every week costs **~$0.10/week (~$0.40/month)** on the Free tier (even less with Bronze/Silver/Gold Store discounts on Starter, Scale, and Business plans).

---

## Free n8n Workflow (Lite)

Import [`n8n/workflow-lite.json`](./n8n/workflow-lite.json) into your n8n instance to run automated weekly compliance digests:

1. **Weekly Stack Compliance Schedule** — runs every week automatically.
2. **Define Monitored Tech Stack** — preconfigured with `pablovns~tech-stack-eol-radar`, `warningDays`, `criticalDays`, and an example `stacks` array.
3. **Query Tech Stack EOL Radar on Apify** — calls `POST https://api.apify.com/v2/acts/{{ $json.actorId }}/run-sync-get-dataset-items` using **HTTP Header Auth**.
4. **Classify Risk Tiers and Build Digest** — groups items into `EOL_EXPIRED`, `WARNING_30D`, `WARNING_90D`, `SAFE`, and `UNKNOWN`, outputting both Slack Markdown and a plain-text Executive Digest.
5. **Route Critical or Expiring Stacks** — branches on `actionableCount > 0`.
6. **Format High-Priority Compliance Alert** *(True branch)* — ready to connect to Slack, Email, Jira, or Linear.
7. **Log Healthy Stack Audit Summary** *(False branch)* — generates a timestamped SOC2 evidence record even when zero stacks are expiring.

*(The downloadable `n8n/workflow-lite.json` template contains zero hardcoded tokens, personal IDs, tracking links, or affiliate links.)*

---

## License

MIT
