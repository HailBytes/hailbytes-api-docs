# HailBytes API Documentation

> Official API and MCP server documentation for **HailBytes ASM** (Attack Surface Management) and **HailBytes SAT** (Security Awareness Training).

[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)
[![OpenAPI 3.0/3.1](https://img.shields.io/badge/OpenAPI-3.0%2F3.1-blue.svg)](https://spec.openapis.org/oas/v3.1.0)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-purple.svg)](https://modelcontextprotocol.io)
[![API Docs](https://img.shields.io/badge/API%20Docs-rendered-blue)](https://hailbytes.github.io/hailbytes-api-docs/)

---

## Overview

This repository contains the complete API reference, OpenAPI specifications (ASM: 3.1, SAT: 3.0) and MCP connection details for the HailBytes platform.

- **HailBytes ASM** — continuous attack surface discovery, asset inventory, and vulnerability correlation for enterprise security teams and MSSPs.
- **HailBytes SAT** — automated security awareness training delivery, phishing simulation, and compliance reporting.

📖 **Full documentation:** [hailbytes.com/docs](https://hailbytes.com/docs)
🔍 **Interactive API reference:** [hailbytes.github.io/hailbytes-api-docs](https://hailbytes.github.io/hailbytes-api-docs/)

---

## Contents

| Path | Description |
|------|-------------|
| `asm/openapi.yaml` | OpenAPI 3.1 spec for the ASM REST API |
| `sat/openapi.yaml` | OpenAPI 3.0.3 spec for the SAT REST API |
| `guides/` | Integration guides (SIEM, ticketing, MSSP multi-tenant) *(coming soon)* |
| `sdk/` | SDK examples (Python, Go, TypeScript) *(coming soon)* |
| `postman/` | Postman collections for both APIs *(coming soon)* |

---

## Quick Start

ASM and SAT run on your own instances, deployed from the AWS or Azure Marketplace. Every request goes to your host; there is no HailBytes-hosted product API.

The two products authenticate differently:

| Product | Header | Where to create a key |
|---------|--------|-----------------------|
| ASM | `X-API-Key: <api-key>` | Settings, API Keys (older releases: TAXII 2.1 page). System administrators |
| SAT | `Authorization: Bearer <api-key>` | Account settings |

A key acts as the user who owns it, with that user's access.

### ASM: list your targets

```bash
curl "https://<your-asm-host>/api/v1/listTargets/?project=<project-slug>" \
  -H "X-API-Key: <api-key>"
```

### ASM: start a scan

Only scan targets you are authorised to test.

```bash
curl -X POST "https://<your-asm-host>/api/v1/action/initiate-scan/" \
  -H "X-API-Key: <api-key>" \
  -H "Content-Type: application/json" \
  -d '{"project": "<project-slug>", "target": "example.com"}'
```

### SAT: list campaigns

```bash
curl "https://<your-sat-host>/api/campaigns/" \
  -H "Authorization: Bearer <api-key>"
```

---

## MCP Server

Each product has its own [Model Context Protocol](https://modelcontextprotocol.io) server, on the same instance, over Streamable HTTP.

| Product | Endpoint | Header |
|---------|----------|--------|
| ASM | `https://<your-asm-host>/mcp/` | `X-API-Key: <api-key>` |
| SAT | `https://<your-sat-host>/api/mcp/` (include the admin port if it is not 443, for example `:3333`) | `Authorization: Bearer <api-key>` |

For Claude Code, put this in `.mcp.json` at your project root (it does not read MCP servers from `settings.json`):

```json
{
  "mcpServers": {
    "hailbytes-asm": {
      "type": "http",
      "url": "https://<your-asm-host>/mcp/",
      "headers": { "X-API-Key": "<api-key>" }
    },
    "hailbytes-sat": {
      "type": "http",
      "url": "https://<your-sat-host>/api/mcp/",
      "headers": { "Authorization": "Bearer <api-key>" }
    }
  }
}
```

The ASM server needs an ASM release newer than December 2026. A SAT scoped API token needs the `all` scope to use MCP.

---

## MSSP & Multi-Tenant

HailBytes supports MSSP deployments with tenant isolation, delegated API keys, and per-tenant reporting. A full integration guide is coming soon.

---

## Contributing

Before opening an issue or PR, please check [CONTRIBUTING.md](CONTRIBUTING.md) —
in particular, search existing open issues/PRs first to avoid duplicating
work already in flight.

## Support

- 📧 [support@hailbytes.com](mailto:support@hailbytes.com)
- 📖 [hailbytes.com/docs](https://hailbytes.com/docs)
- 🔒 Security issues: see [SECURITY.md](SECURITY.md)

---

## License

Mozilla Public License 2.0 — see [LICENSE](LICENSE) for details.
