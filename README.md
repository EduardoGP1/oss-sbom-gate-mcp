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

---

## Quick Connect (Remote MCP — No Local Install)

### Option A — Direct Remote MCP Endpoint (Bearer Token)
Works with **Claude Code**, **Cursor**, **VS Code**, and any Streamable HTTP MCP client. Create an API token in your [Apify Console](https://console.apify.com/settings/integrations).

**Claude Code (CLI):**
```bash
claude mcp add oss-sbom-gate --transport http [https://veritasops--oss-sbom-gate.apify.actor/mcp](https://veritasops--oss-sbom-gate.apify.actor/mcp) --header "Authorization: Bearer YOUR_APIFY_TOKEN"
