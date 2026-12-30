<div align="center">

<img src="https://flycrawl.net/images/logo_animated.gif" width="84" alt="FlyCrawl Logo" />

# FlyCrawl — Web Crawl, RAG & Technical SEO/GEO Platform

**Turn any live website into clean Fit-Markdown, structured JSON, vector chunks, or White-Label SEO/Magazine deliverables — in the cloud or 100% Self-Hosted via Docker.**

[![Website](https://img.shields.io/badge/Website-flycrawl.net-7C3AED?style=for-the-badge)](https://flycrawl.net)
[![15 Free Tools](https://img.shields.io/badge/15_Free_Tools-Zero_Signup-10B981?style=for-the-badge)](https://flycrawl.net/tools)
[![38 MCP Tools](https://img.shields.io/badge/MCP_Server-38_Native_Tools-2563EB?style=for-the-badge)](https://flycrawl.net/integrations)
[![Self-Hosted Docker](https://img.shields.io/badge/Enterprise-Self--Hosted_Docker-0F172A?style=for-the-badge&logo=docker)](https://flycrawl.net/enterprise)

</div>

---

### Why Engineering & AI Teams Choose FlyCrawl

| Capability | FlyCrawl (`v46`) | Typical Cloud Scrapers |
| :--- | :--- | :--- |
| **3-Tier Hybrid Engine** | **Tier 1:** FastTLS (`<350ms`) · **Tier 2:** Obscura Rust+V8 Stealth (`~35MB RAM`, up to `5.7×` faster than Chrome) · **Tier 3:** Playwright Chromium | Heavy Chromium-only (`500MB+ RAM/tab`) |
| **LLM Token Efficiency** | **83% token reduction** via noise-free Fit-Markdown + Table-Safe RAG JSONL | Raw HTML / noisy Markdown |
| **AI Agent Protocol (MCP)** | **38 Native MCP Tools** over 1 JSON-RPC 2.0 endpoint (Claude, Cursor, Windsurf) | 3–6 basic tools |
| **Smart Zero-LLM Templates** | 1-click `pricing`, `ecommerce`, `jobs`, `contacts` + `RSS / Atom / llms.txt` fast-path | Requires paid LLM credits |
| **Technical SEO & GEO Studio** | Site-Wide 6-Sheet Excel, Internal PageRank SVG, 1-vs-3 Competitor War Room, AI Citation Lab & 1-Click Auto-Fix | Not included |
| **White-Label Magazine** | Turn any URL into an interactive flippable magazine (Zero AI, 10 languages, offline HTML/PDF) | Not included |
| **Self-Hosted Enterprise Docker** | **Zero Data Egress**, Ed25519 Multi-Node (`1–5` servers), BYO-Proxy (`HTTP/HTTPS/SOCKS5`), 9-Language UI | Cloud-only or $2,000+/mo |
| **Fair Billing** | **Zero-Charge on failed/blocked scrapes** · Crypto (USDT/TRX/TON) & Wallet supported | Charges on errors/timeouts |

---

### Real Server Benchmark: Tier-2 Obscura vs. Playwright Chromium

Measured live on production hardware (`POST /render` on identical targets):

| Target | FlyCrawl Tier-2 (`Obscura`) | Playwright Chromium | Speedup |
| :--- | :---: | :---: | :---: |
| `example.com` | **`390 ms`** | `2,248 ms` | **`5.76× faster`** |
| `flycrawl.net` (`331 KB` DOM) | **`2,621 ms`** | `4,644 ms` | **`1.77× faster`** |
| `github.com` (`533 KB` DOM) | **`2,868 ms`** | `3,610 ms` | **`1.26× faster`** |

---

### Quick Start (REST API & 38 Native MCP Tools)

```bash
curl -X POST https://flycrawl.net/api/v1/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://stripe.com/pricing",
    "format": "markdown",
    "template": "pricing"
  }'
```

**Connect Claude Desktop / Cursor / Windsurf to 38 MCP Tools:**
```json
{
  "mcpServers": {
    "flycrawl": {
      "url": "https://flycrawl.net/api/v1/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

---

### Official Repositories & Links

- **[FlyCrawl-ai/flycrawl](https://github.com/FlyCrawl-ai/flycrawl)** — Core Platform Overview, Benchmarks & Docs
- **[FlyCrawl-ai/flycrawl-mcp](https://github.com/FlyCrawl-ai/flycrawl-mcp)** — Official Model Context Protocol (MCP) Server (**38 Tools**)
- **[FlyCrawl-ai/flycrawl-python](https://github.com/FlyCrawl-ai/flycrawl-python)** — Official Python SDK (Drop-in Firecrawl compatible)
- **Live Free Tools Hub:** [flycrawl.net/tools](https://flycrawl.net/tools) (15 Free Tools — No Signup)
- **Self-Hosted Enterprise Docker (7-Day Free Trial):** [flycrawl.net/enterprise](https://flycrawl.net/enterprise)
