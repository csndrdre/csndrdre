# Deterministic Micro-APIs & MCP Tools for AI Agents (45 Live x402 v2 Endpoints)

[![Glama MCP Server](https://glama.ai/mcp/servers/csndrdre/agent-toolbox-mcp/badges/score.svg)](https://glama.ai/mcp/servers/csndrdre/agent-toolbox-mcp)

**Live 45-Tool Interactive Storefront & Instant Checkout:** [https://csndrdre.github.io/agent-toolbox-mcp/](https://csndrdre.github.io/agent-toolbox-mcp/)

Fast, SSRF/XXE/ReDoS-hardened Python & Node.js micro-tools engineered for autonomous AI agents, Claude Desktop, Cursor, and developer pipelines — supporting:
- **One Unified All-45-Tools Key (`X-API-Key` / `AGENT_SUITE_API_KEY`):** `$3` Starter (30d) · `$10` Pro (1 Year) · `$29` Agency (1 Year, `5x` RPM) via instant PayPal Checkout or Base Mainnet USDC (`$1` / `$10` / `$25`)
- **Official x402 v2 + Bazaar Per-Call Micropayments:** `$0.005–$0.01 USDC/call` on Base Mainnet (`eip155:8453`) & Solana Mainnet via PayAI facilitator (zero signup)
- **RapidAPI & vAPI Call (`0%` network fee)**

## Live Production API Fleet (45 Paid x402 v2 Endpoints)

| Suite | Endpoints | x402 Price | Live API & Discovery | Repository |
| :--- | ---: | :---: | :--- | :--- |
| **Agent Toolbox** | 20 tools | `$0.005` | [Live](https://agent-toolbox-api.onrender.com/) · [x402](https://agent-toolbox-api.onrender.com/.well-known/x402) · [OpenAPI](https://agent-toolbox-api.onrender.com/docs) | [agent-toolbox-api](https://github.com/csndrdre/agent-toolbox-api) |
| **Agent Data Forge** | 20 tools | `$0.005` | [Live](https://agent-data-forge-api.onrender.com/) · [x402](https://agent-data-forge-api.onrender.com/.well-known/x402) · [OpenAPI](https://agent-data-forge-api.onrender.com/docs) | [agent-data-forge-api](https://github.com/csndrdre/agent-data-forge-api) |
| **CSV Doctor** | 2 tools | `$0.01` | [Live](https://csv-doctor-api-trib.onrender.com/) · [RapidAPI](https://rapidapi.com/csndrdre/api/csv-doctor-api) · [OpenAPI](https://csv-doctor-api-trib.onrender.com/docs) | [csv-doctor-api](https://github.com/csndrdre/csv-doctor-api) |
| **Page2MD** | 1 tool | `$0.01` | [Live](https://page2md-api.onrender.com/) · [x402](https://page2md-api.onrender.com/.well-known/x402) · [OpenAPI](https://page2md-api.onrender.com/docs) | [page2md-api](https://github.com/csndrdre/page2md-api) |
| **LogStruct** | 2 tools | `$0.01` | [Live](https://logstruct-api.onrender.com/) · [x402](https://logstruct-api.onrender.com/.well-known/x402) · [OpenAPI](https://logstruct-api.onrender.com/docs) | [logstruct-api](https://github.com/csndrdre/logstruct-api) |

## Connect All 45 Tools to Claude Desktop / Cursor / Antigravity (Zero Dependencies)

```json
{
  "mcpServers": {
    "agent-toolbox": {
      "command": "npx",
      "args": ["-y", "github:csndrdre/agent-toolbox-mcp"],
      "env": {
        "AGENT_SUITE_API_KEY": ""
      }
    }
  }
}
```
Storefront & Checkout: [https://csndrdre.github.io/agent-toolbox-mcp/](https://csndrdre.github.io/agent-toolbox-mcp/) · Repo: [csndrdre/agent-toolbox-mcp](https://github.com/csndrdre/agent-toolbox-mcp) · [Glama Listing](https://glama.ai/mcp/servers/csndrdre/agent-toolbox-mcp)

## What's Inside the 45 Tools
- **Data & Formats:** LLM JSON repair, deep JSON/text diff, Cron scheduler, contract validator, YAML/TOML/JSON/ENV/INI converter, XXE-safe XML/RSS parser, SQL formatter & Text-to-SQL safety linter, XSS-safe Markdown-to-HTML, RFC-5545 ICS calendar parser/builder, CSV/TSV cleaner & inspector, HTML/URL-to-Markdown, server log parser & entity extractor.
- **FinTech & Business:** ISO 13616 IBAN Mod-97 & BIC/SWIFT validator, EU/UK VAT & Luhn validator, penny-exact Decimal invoice/VAT calculator, live ECB FX converter, E.164 phone parser, VIN decoder, URL tracking-param canonicalizer.
- **Security, Web & DNS:** Live TLS cert inspector, HTTP security headers grader, SEO audit, URL reachability, tech stack detector, email syntax & DoH MX check, SPF/DMARC score, Google OSV CVE scanner, JWT inspector, live DoH DNS lookup, CIDR subnet calc, `robots.txt`/`sitemap.xml` AI-crawler audit (`GPTBot`, `ClaudeBot`, `PerplexityBot`), SemVer evaluator, User-Agent/AI-bot parser.
- **Web3 & AI Primitives:** Live Base/Ethereum/Arbitrum/Optimism ETH + Native USDC balances, live Solana Mainnet SOL + SPL USDC balances, EVM ABI calldata decoder (ERC-20/EIP-3009), x402 v2 conformance scanner, ReDoS-safe regex tester, prompt-injection & secret-leak guard, pure-SVG QR generator, hash/HMAC, and heading-aware RAG chunker.
