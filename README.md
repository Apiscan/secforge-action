# ApiScan GitHub Action

> Scan your API for security vulnerabilities on every PR. Block merges on CRITICAL findings. Results in the GitHub Security tab.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![ApiScan](https://img.shields.io/badge/Powered%20by-ApiScan-00FF9C)](https://apiscan.ai)

## Quick Start

```yaml
# .github/workflows/apiscan.yml
name: API Security Scan

on:
  pull_request:
  push:
    branches: [main, master]

jobs:
  apiscan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write   # for SARIF upload to Security tab
      pull-requests: write     # for PR comments

    steps:
      - uses: actions/checkout@v4

      - name: ApiScan Security Scan
        uses: Apiscan/secforge-action@v1
        with:
          url: https://api.example.com
          fail-on: CRITICAL
```

## What It Does

- **Scans your API** with 16 security plugins covering the full OWASP API Top 10
- **Posts a PR comment** with a severity summary and top findings
- **Uploads SARIF** to GitHub's Security tab (under Code Scanning)
- **Blocks merges** if findings at or above your threshold are detected
- **Zero configuration** — just provide a URL

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target API URL to scan |
| `fail-on` | ❌ | `CRITICAL` | Block PR on findings at or above this severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `none`) |
| `plugins` | ❌ | all 16 | Comma-separated plugin list |
| `upload-sarif` | ❌ | `true` | Upload SARIF to GitHub Security tab |
| `comment-pr` | ❌ | `true` | Post findings summary as PR comment |
| `api-key` | ❌ | — | ApiScan API key — enables SaaS dashboard reporting |

## Outputs

| Output | Description |
|--------|-------------|
| `findings-count` | Total findings |
| `critical-count` | CRITICAL findings |
| `high-count` | HIGH findings |
| `sarif-path` | Path to SARIF file |

## Examples

### Block on HIGH and above

```yaml
- uses: Apiscan/secforge-action@v1
  with:
    url: ${{ secrets.API_URL }}
    fail-on: HIGH
```

### Run specific plugins only

```yaml
- uses: Apiscan/secforge-action@v1
  with:
    url: https://api.example.com
    plugins: cors,jwt,auth,rate_limit
    fail-on: HIGH
```

### Use with SaaS dashboard (full reports, AI analysis)

Get an API key at [app.apiscan.ai/integrations](https://app.apiscan.ai/integrations), add it as a repository secret, then:

```yaml
- uses: Apiscan/secforge-action@v1
  with:
    url: https://api.example.com
    api-key: ${{ secrets.APISCAN_API_KEY }}
    fail-on: CRITICAL
```

### Conditional on environment

```yaml
- uses: Apiscan/secforge-action@v1
  if: github.event_name == 'pull_request'
  with:
    url: ${{ vars.STAGING_API_URL }}
    fail-on: HIGH
    comment-pr: true
```

## SARIF + GitHub Security Tab

When `upload-sarif: true` (default), findings are uploaded to GitHub's Security tab under **Code Scanning**. Requires `security-events: write` permission.

![GitHub Security Tab](https://apiscan.ai/og-image.png)

## PR Comment Example

```
🔴 ApiScan Security Scan — 3 findings detected

| Severity | Count |
|---|---|
| 🔴 CRITICAL | 1 |
| 🟠 HIGH | 2 |

Top findings:
- 🔴 CORS Wildcard Origin — cors (CWE-942)
- 🟠 JWT Algorithm Confusion — jwt (CWE-347)
- 🟠 Missing Rate Limiting — rate_limit (CWE-799)

⛔ Merge blocked — CRITICAL findings must be resolved.
```

## Available Plugins

| Plugin | OWASP Category | CWE |
|--------|---------------|-----|
| `cors` | API8 Misconfiguration | CWE-942 |
| `jwt` | API2 Broken Auth | CWE-347 |
| `auth` | API2 Broken Auth | CWE-287 |
| `rate_limit` | API4 Resource Consumption | CWE-799 |
| `headers` | API8 Misconfiguration | CWE-693 |
| `tls` | API8 Misconfiguration | CWE-326 |
| `bola` | API1 BOLA | CWE-639 |
| `ssrf` | API7 SSRF | CWE-918 |
| `injection` | API8 Misconfiguration | CWE-89 |
| `mass_assignment` | API3 Property Auth | CWE-915 |
| `oauth2` | API2 Broken Auth | CWE-601 |
| `apikey` | API2 Broken Auth | CWE-522 |
| `graphql` | API9 Inventory | CWE-400 |
| `bfla` | API5 BFLA | CWE-285 |
| `misconfiguration` | API8 Misconfiguration | CWE-16 |
| `sensitive_data` | API3 Property Auth | CWE-200 |

## License

MIT — see [LICENSE](LICENSE)

---

**[ApiScan](https://apiscan.ai)** · [Docs](https://apiscan.ai/docs) · [Dashboard](https://app.apiscan.ai) · [CLI](https://github.com/Apiscan/secforge)
