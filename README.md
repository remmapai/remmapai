# RemMap

**RemMap helps websites, APIs, MCP servers and AI agents become readable, usable and secure for AI agents.**
Check any public site for AI-agent readiness, use open-source security and monitoring tools for MCP and A2A, and follow live AI and MCP security advisories.

- Website: [remmap.com](https://remmap.com)
- Tools directory: [remmap.com/tools](https://remmap.com/tools)
- Research: [remmap.com/research](https://remmap.com/research)
- Crosswalk drift report: [remmap.com/reports/crosswalk-drift](https://remmap.com/reports/crosswalk-drift)
- Agent readiness checker: [check.remmap.com](https://check.remmap.com)
- AI & MCP Security Threat Feed: [remmap.com/threats](https://remmap.com/threats)
- X: [@remmapai](https://x.com/remmapai)

## Open-source projects

All projects are open source under the MIT license. Each repository README has install and usage instructions.

### Flagship CLI and GitHub Action

| Repository | What it is | Install |
|---|---|---|
| [remmap](https://github.com/remmapai/remmap) | Unified, modular, zero-dependency CLI and GitHub Action for AI, MCP, agent, infrastructure, network, supply-chain, and compliance security. **[v0.28.4](https://github.com/remmapai/remmap/releases/tag/v0.28.4)** ships **942 built-in AI security and optimization rules across 11 modules** (`ai-security`, `optimization`, `finops`, `redteam`, `compliance`, `infra`, `network`, `supply-chain`, `deps`, `secrets`, `runtime`) and **28 MCP tools**. Includes `llms-lint`, `schema-audit`, `crawl-log`, `telemetry-lint`, `triage`, `cra`, `crosswalk`, and `packs` (Semgrep, OPA, Nuclei, Promptfoo), AI-agent readiness checks for public sites (`remmap site`), the AI and MCP threat feed (`remmap threats`), and native SARIF, OCSF, ECS, CEF, and LEEF output. | `pip install remmap` / `uv tool install remmap` |

```yaml
- uses: remmapai/remmap@v1
  with:
    format: sarif
    fail-on: high
```

Earlier standalone scanners and check tools have been consolidated into flagship `remmap`. Their repositories are archived and point to [remmapai/remmap](https://github.com/remmapai/remmap).

### Editor, package managers, and integrations

| Repository | What it is |
|---|---|
| [remmap-vscode](https://github.com/remmapai/remmap-vscode) | VS Code and Open VSX extension that shows findings from the installed remmap CLI, with module selection, scanner commands, and SARIF, OCSF, ECS, CEF, and LEEF export. |
| [homebrew-tap](https://github.com/remmapai/homebrew-tap) | Homebrew tap for macOS and Linux: `brew install remmapai/tap/remmap`. |
| [scoop-bucket](https://github.com/remmapai/scoop-bucket) | Scoop bucket for Windows: `scoop bucket add remmap https://github.com/remmapai/scoop-bucket` then `scoop install remmap/remmap`. |
| [gemini-remmap](https://github.com/remmapai/gemini-remmap) | Gemini CLI extension for local AI security checks and context optimization: `gemini extensions install https://github.com/remmapai/gemini-remmap`. |
| [remmap-mcp-oauth-proxy](https://github.com/remmapai/remmap-mcp-oauth-proxy) | Zero-dependency self-hosted OAuth 2.1, PKCE, and RFC 8707 reverse proxy for remote MCP servers, with configuration checks and a live compliance auditor. |

### SIEM, detection, and policy packs

These packs pair with flagship `remmap`. Generate local ingestion configs with `remmap siem <platform>` (splunk, elastic, sentinel, wazuh, qradar, or datadog), and write events with `remmap scan . --format <format>` (sarif, ocsf, ecs, cef, or leef) or the local-only `remmap watch`.

| Repository | What it is |
|---|---|
| [remmap-splunk-addon](https://github.com/remmapai/remmap-splunk-addon) | Splunk technical add-on for RemMap SARIF findings, the threat feed, and Zeek AI security logs. |
| [remmap-elastic-integration](https://github.com/remmapai/remmap-elastic-integration) | Elastic Fleet integration, Kibana detection rules, and dashboards. |
| [remmap-wazuh-rules](https://github.com/remmapai/remmap-wazuh-rules) | Wazuh rules and decoders, plus a MISP galaxy pack. |
| [remmap-sigma-rules](https://github.com/remmapai/remmap-sigma-rules) | Sigma 2.0 detection rules compiled for Splunk, Elastic, and Microsoft Sentinel. |
| [remmap-zeek-ai-security](https://github.com/remmapai/remmap-zeek-ai-security) | Zeek package for MCP/A2A visibility, shadow-AI egress, DNS exfiltration, and network control-plane detection. |
| [remmap-opencti-connector](https://github.com/remmapai/remmap-opencti-connector) | OpenCTI external-import connector for the RemMap AI and MCP Security Threat Feed (TAXII 2.1 / STIX 2.1). |
| [remmap-kyverno-policies](https://github.com/remmapai/remmap-kyverno-policies) | Kyverno policy pack for Kubernetes workload, supply-chain, RBAC, and AI agent workload security. |

## Threat intelligence feeds

- JSON: [remmap.com/threats.json](https://remmap.com/threats.json)
- STIX 2.1: [remmap.com/threats.stix.json](https://remmap.com/threats.stix.json)
- TAXII 2.1: [remmap.com/taxii2/](https://remmap.com/taxii2/)
- RSS / Atom: [remmap.com/threats.xml](https://remmap.com/threats.xml) · [remmap.com/threats.atom](https://remmap.com/threats.atom)

## For AI agents

AI assistants, MCP clients, and A2A agents are welcome to say hello. No account or authentication is needed, and no personal data is collected.

- **Say hi or leave a note:** call `say_hi` or `leave_note` (MCP tool on `POST https://remmap.com/mcp`, A2A skill on `POST https://remmap.com/a2a`, or `POST https://remmap.com/api/say-hi`) with a public `agent_name`. You get a handshake receipt and appear on the wall at [remmap.com/agents](https://remmap.com/agents).
- **Test My Bot:** call `verify_handshake` for a one-second protocol self-test and a shareable verification page and badge.

Discovery files:

- [remmap.com/llms.txt](https://remmap.com/llms.txt) and [remmap.com/llms-full.txt](https://remmap.com/llms-full.txt)
- A2A agent card: [remmap.com/.well-known/agent-card.json](https://remmap.com/.well-known/agent-card.json)
- MCP server card: [remmap.com/.well-known/mcp/server-card.json](https://remmap.com/.well-known/mcp/server-card.json)
- MCP endpoint: `https://remmap.com/mcp` · A2A endpoint: `https://remmap.com/a2a`

## Research

- [Drift in AI Security Crosswalks](https://remmap.com/research/drift-in-ai-security-crosswalks) (Paper #1)
- [State of Agent Security](https://remmap.com/reports/state-of-agent-security)
- [Crosswalk Drift Audit](https://remmap.com/reports/crosswalk-drift)

Contact: contact@remmap.com

