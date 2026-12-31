<div align="center">
  <img src="./assets/super-api-logo.png" alt="SUPER-API" width="160" />

  <h1>SUPER-API</h1>

  <p>
    <strong>A Rust API gateway and remote MCP edge server — native or on Cloudflare Workers (Wasm).</strong>
  </p>

  <p>
    <a href="https://super-api.net">Website</a> ·
    <a href="https://console.super-api.cloud">Console</a> ·
    <a href="https://install.super-api.net">CLI Installer</a> ·
    <a href="https://github.com/super-api-cloud/super-api/releases">Releases</a>
  </p>
</div>

---

**SUPER-API** combines declarative YAML routing and fan-out response aggregation with OAuth 2.1 PKCE, scoped Personal Access Tokens, and an integrated multi-theme Workbench UI.

## Quick Start

Install the `super-api-ctl` CLI:

```sh
# macOS & Linux
curl -fsSL https://install.super-api.net | bash
```

```powershell
# Windows (PowerShell)
irm https://install.super-api.net/install.ps1 | iex
```

Define a gateway flow in `super-api.yaml`:

```yaml
schema: v1
gateway:
  service:
    name: super-api-worker
  server:
    port: 7805
  routing:
    flows:
      - path: /mcp
        method: POST
        middlewares:
          - name: service_binding_auth
            source: builtin
            config:
              resource: https://console.super-api.cloud/mcp
              required_scopes:
                - mcp:read
              browser_login_redirect: false
        upstreams:
          - name: mcp
            hosts: local://mcp
```

## Capabilities

- **Declarative YAML Gateway** — Path/method routing, fan-out scatter/gather aggregation, streaming proxy, retries, load balancing, circuit breakers, and built-in middlewares (`auth`, `service_binding_auth`, `cors`, `compressor`, `masker`, `case_transform`, `logger`, `recoverer`, and Durable Object rate limiting).
- **Remote MCP Edge Server** — Streamable HTTP / JSON-RPC 2.0 endpoint (`POST /mcp`) protected by OAuth 2.1, RFC 9728 Protected Resource Metadata (`/.well-known/oauth-protected-resource`), and scoped Personal Access Tokens (`sapi_...`).
- **Integrated Workbench UI** — Server-rendered UI for managing domains, keys, and sessions with OAuth 2.1 PKCE and a multi-theme switcher.
- **Dual Deployment Target** — Run natively (`super-api-server`) with `super-api-ctl`, or deploy globally to Cloudflare Workers (Wasm).

## Ecosystem

| Resource | Description |
| --- | --- |
| [`super-api-cloud`](https://github.com/super-api-cloud) | GitHub organization for SUPER-API |
| [`super-api-cloud/super-api`](https://github.com/super-api-cloud/super-api) | Public `super-api-ctl` CLI releases and polyglot SDK (Rust, TypeScript, Python, Go, Kotlin, Ruby) |
| [`install.super-api.net`](https://install.super-api.net) | Cross-platform remote installer (`macOS`, `Linux`, `Windows`) |
| [`console.super-api.cloud`](https://console.super-api.cloud) | Hosted Workbench UI and remote MCP endpoint |
| [`super-api.net`](https://super-api.net) | Marketing site and contact |

---

<p align="center">
  Built in Rust · Designed for the edge
</p>
