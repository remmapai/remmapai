# RemMap

**RemMap helps websites, APIs, MCP servers and AI agents become readable, usable and secure for AI agents.**
Check any public site for AI-agent readiness, use open-source security and monitoring tools for MCP and A2A, and follow live AI and MCP security advisories.

- Website: [remmap.com](https://remmap.com)
- Tools directory: [remmap.com/tools](https://remmap.com/tools)
- Research: [remmap.com/research](https://remmap.com/research)
- Crosswalk drift report: [remmap.com/reports/crosswalk-drift](https://remmap.com/reports/crosswalk-drift)
- Agent readiness checker: [check.remmap.com](https://check.remmap.com)
- Commerce MCP server: [commerce.remmap.com](https://commerce.remmap.com)
- AI & MCP Security Threat Feed: [remmap.com/threats](https://remmap.com/threats)
- X: [@remmapai](https://x.com/remmapai)

## Open-source projects

All projects are open source under the MIT license. Each repository README has install and usage instructions.

### AI agent readiness

| Repository | What it is | Install |
|---|---|---|
| [remmap-cli](https://github.com/remmapai/remmap-cli) | Zero-dependency Python and Node.js command-line clients and SDKs for RemMap Check: audit, fix, and verify AI-agent readiness. | `pip install remmap-check` / `npx @remmap/check` |
| [remmap-readiness-action](https://github.com/remmapai/remmap-readiness-action) | GitHub Action for AI-agent readiness checks in CI, with an optional threat-feed gate. | See README |
| [remmap-readiness-monitor](https://github.com/remmapai/remmap-readiness-monitor) | CLI and scheduled GitHub Action that tracks a website's AI-agent readiness score and changes to its llms.txt and agent card over time. | See README |
| [remmap-llms-lint](https://github.com/remmapai/remmap-llms-lint) | Zero-dependency llms.txt and llms-full.txt linter for the CLI and CI, checking llmstxt.org structure, link health, token budgets, and freshness. | `pip install remmap-llms-lint` |

### MCP and agent security

| Repository | What it is | Install |
|---|---|---|
| [remmap-mcp-scan](https://github.com/remmapai/remmap-mcp-scan) | Offline static security scanner for MCP servers, tool manifests, and mcp.json configs, with SARIF output. | See README |
| [remmap-guard](https://github.com/remmapai/remmap-guard) | 100% local, zero-dependency prompt-injection and tool-output guardrail, available as a Python library, CLI, and stdio MCP server. | See README |
| [remmap-security-packs](https://github.com/remmapai/remmap-security-packs) | Security-harness packs for MCP servers and A2A agents, including Nuclei templates and promptfoo tests for the OWASP agentic risks. | See README |
| [remmap-crosswalk](https://github.com/remmapai/remmap-crosswalk) | Living, machine-readable crosswalk and drift detector for AI and agent security frameworks, including MITRE ATLAS and the OWASP GenAI mappings. Found 6 of 31 cited MITRE ATLAS IDs stale in OWASP GenAI Crosswalk v4.0.0 ([drift report](https://remmap.com/reports/crosswalk-drift)). | `pip install remmap-crosswalk` |

### MCP server health and conformance

| Repository | What it is | Install |
|---|---|---|
| [remmap-mcp-monitor](https://github.com/remmapai/remmap-mcp-monitor) | Synthetic monitoring and uptime checks for MCP servers, as a CLI and scheduled GitHub Action. | See README |
| [remmap-mcp-conformance](https://github.com/remmapai/remmap-mcp-conformance) | Zero-dependency MCP server conformance, schema, and security-header test suite for the CLI and CI. | `pip install remmap-mcp-conformance` |
| [remmap-commerce-mcp](https://github.com/remmapai/remmap-commerce-mcp) | Read-only MCP server that helps AI shopping agents discover online stores, their markets, currencies, and public discovery endpoints. | See README |

### Threat intelligence

| Repository | What it is | Install |
|---|---|---|
| [remmap-threat-feed](https://github.com/remmapai/remmap-threat-feed) | Zero-dependency npm and Python clients for the RemMap AI & MCP Security Threat Feed. | `pip install remmap-threats` / `npx @remmap/threat-feed` |
| [remmap-opencti-connector](https://github.com/remmapai/remmap-opencti-connector) | OpenCTI external-import connector for the RemMap AI & MCP Security Threat Feed (TAXII 2.1 / STIX 2.1). | See README |
| [remmap-xmcp-header-guard](https://github.com/remmapai/remmap-xmcp-header-guard) | Zero-dependency MCP HTTP & gateway header auditor: X-Mesh-Mcp-Tool spoofing guard, Origin/DNS-rebinding, CORS, Host, and session hygiene. | `pip install remmap-xmcp-header-guard` |

Package managers: [Homebrew tap](https://github.com/remmapai/homebrew-tap) (macOS and Linux) and [Scoop bucket](https://github.com/remmapai/scoop-bucket) (Windows).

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

