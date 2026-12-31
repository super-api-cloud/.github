<div align="center">
  <img src="./assets/super-api-logo.png" alt="SUPER-API" width="160" />

  <h1>SUPER-API</h1>

  <p>
    <strong>Managed API gateway and remote MCP platform, built in Rust and running at the edge.</strong>
  </p>

  <p>
    <a href="https://super-api.net">Website</a> ·
    <a href="https://console.super-api.cloud">Console</a> ·
    <a href="https://install.super-api.net">CLI Installer</a> ·
    <a href="https://github.com/super-api-cloud/super-api/releases">Releases</a>
  </p>
</div>

---

**SUPER-API** is a hosted API gateway and remote MCP platform. Define your APIs and MCP tools declaratively in YAML, sync them with `super-api-ctl`, and serve them globally at the edge with OAuth 2.1 PKCE and scoped Personal Access Tokens.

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

Sign in and sync your gateway manifest:

```sh
super-api-ctl auth login
super-api-ctl init
super-api-ctl validate
super-api-ctl sync
```

## Capabilities

- **Declarative YAML Gateway** — Path/method routing, fan-out scatter/gather aggregation, streaming proxy, retries, load balancing, circuit breakers, and built-in middlewares (`auth`, `cors`, `compressor`, `masker`, `case_transform`, `logger`, `recoverer`, and rate limiting).
- **Remote MCP Endpoint** — Streamable HTTP / JSON-RPC 2.0 endpoint (`POST /mcp`) protected by OAuth 2.1, RFC 9728 Protected Resource Metadata (`/.well-known/oauth-protected-resource`), and scoped Personal Access Tokens (`sapi_...`).
- **Hosted Console** — Manage domains, API keys, projects, and sessions with OAuth 2.1 PKCE at [console.super-api.cloud](https://console.super-api.cloud).
- **CLI & Polyglot SDKs** — Official `super-api-ctl` binaries and SDKs for TypeScript, Python, Go, Rust, Kotlin/JVM, and Ruby.

## Enterprise

Need **On-Prem / Self-Hosted** deployment or **Federated VPC Enclaves** to keep secrets and PII inside your own VPC over an outbound encrypted tunnel (port 443, zero inbound firewall holes)? Contact [sales@super-api.cloud](mailto:sales@super-api.cloud).

## Ecosystem

| Resource | Description |
| --- | --- |
| [`super-api-cloud/super-api`](https://github.com/super-api-cloud/super-api) | Official `super-api-ctl` CLI releases and polyglot SDK (TypeScript, Python, Go, Rust, Kotlin, Ruby) |
| [`install.super-api.net`](https://install.super-api.net) | Cross-platform CLI installer (`macOS`, `Linux`, `Windows`) |
| [`console.super-api.cloud`](https://console.super-api.cloud) | Hosted console and remote MCP endpoint |
| [`super-api.net`](https://super-api.net) | Product site and pricing |

---

<p align="center">
  Built in Rust · Running at the edge
</p>
