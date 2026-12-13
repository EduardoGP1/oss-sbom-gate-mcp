# OSS Supply Chain, SBOM & License Risk Gate (Remote MCP Server + Apify Actor)

Fast, zero-setup B2B supply chain security gate for AI coding agents and CI/CD pipelines. Audits `package.json`, `requirements.txt`, CycloneDX/SPDX SBOMs, and individual packages against **OSV.dev** and **deps.dev** in seconds — returning an actionable `PASS`, `WARN`, or `BLOCK` verdict.

- **Hosted on Apify Store:** https://apify.com/veritasops/oss-sbom-gate
- **Remote MCP Endpoint (Streamable HTTP):** `https://veritasops--oss-sbom-gate.apify.actor/mcp`
- **Supported Ecosystems:** `npm`, `PyPI`, `Go`, `Maven`, `crates.io`, `NuGet`, `RubyGems`

## What It Catches

- **Known Vulnerabilities (CVEs/GHSAs/PYSECs):** Deduplicated aliases, CVSS severity scoring, and minimum fixed upgrade versions via OSV.dev.
- **Copyleft & Restricted Licenses:** Configurable policy blocking licenses like `GPL`, `AGPL`, `SSPL`, `EUPL`, and `CPAL` via deps.dev.
- **AI-Hallucinated Packages & Typosquatting:** Flags packages not found in official registries (`unknown_or_possible_hallucination: true`) before agents install them.
- **Deprecated & Unpinned Dependencies:** Surfaces maintenance and reproducibility risks automatically.

## Quick Connect (Remote MCP — No Local Install)

### Option A — Direct Remote MCP Endpoint (Bearer Token)

Works with **Claude Code**, **Cursor**, **VS Code**, and any Streamable HTTP MCP client. Create an API token in your [Apify Console](https://console.apify.com/settings/integrations).

**Claude Code (CLI):**

```bash
claude mcp add oss-sbom-gate --transport http [https://veritasops--oss-sbom-gate.apify.actor/mcp](https://veritasops--oss-sbom-gate.apify.actor/mcp) --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

**Cursor / Windsurf / Generic MCP JSON (`mcp.json`):**

```json
{
  "mcpServers": {
    "oss-sbom-gate": {
      "url": "[https://veritasops--oss-sbom-gate.apify.actor/mcp](https://veritasops--oss-sbom-gate.apify.actor/mcp)",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Option B — Apify Hosted MCP Gateway (Browser OAuth, No Token Needed)

For **Claude.ai**, **Claude Desktop**, **ChatGPT**, or **VS Code** with one-click OAuth sign-in:

- **Server URL:** `https://mcp.apify.com?tools=veritasops/oss-sbom-gate`

## Available MCP Tools

| Tool | Purpose | Key Parameters |
| :--- | :--- | :--- |
| `audit_manifest` | Audits an entire manifest or SBOM in batch and returns a global `PASS` / `WARN` / `BLOCK` verdict with upgrade paths. | `manifest_content`, `manifest_type` (`auto`, `package.json`, `requirements.txt`, `cyclonedx`, `spdx`, `json_list`), `block_on_severity` (`HIGH`), `blocked_licenses`, `block_on_unknown_package` |
| `check_package` | Fast single-package pre-install check for AI coding agents before running `npm install` or `pip install`. | `ecosystem`, `name`, `version`, `block_on_severity`, `blocked_licenses` |

## Transparent Pay-Per-Event Pricing (Apify Store)

- **Audit call:** `$0.02` per audit request
- **Package audited:** `$0.006` per unique package (`$6.00 / 1,000 packages`, with automatic Store tier discounts down to `$4.20 / 1,000` on Business plans)
- **Zero-charge validation:** Invalid or empty inputs return a structured error with zero billing.
- **Free tier testing:** Free Apify accounts can test up to 25 packages per audit call out of the box.

Start directly on Apify Store: https://apify.com/veritasops/oss-sbom-gate
