# RemMap

**RemMap helps websites, APIs, MCP servers and AI agents become readable, usable and secure for AI agents.**
Check any public site for AI-agent readiness, use free open-source security and monitoring tools for MCP and A2A, and follow live AI and MCP security advisories.

- Website: [remmap.com](https://remmap.com)
- Tools directory: [remmap.com/tools](https://remmap.com/tools)
- Research: [remmap.com/research](https://remmap.com/research)
- Agent readiness checker: [check.remmap.com](https://check.remmap.com)
- Commerce MCP server: [commerce.remmap.com](https://commerce.remmap.com)
- AI & MCP Security Threat Feed: [remmap.com/threats](https://remmap.com/threats)
- X: [@remmapai](https://x.com/remmapai)

## Open-source projects

All projects are free and open source. Each repository README has install and usage instructions.

### AI agent readiness

| Repository | What it is |
|---|---|
| [remmap-cli](https://github.com/remmapai/remmap-cli) | Zero-dependency Python and Node.js command-line clients and SDKs for RemMap Check: audit, fix, and verify AI-agent readiness. |
| [remmap-readiness-action](https://github.com/remmapai/remmap-readiness-action) | GitHub Action for AI-agent readiness checks in CI, with an optional threat-feed gate. |
| [remmap-readiness-monitor](https://github.com/remmapai/remmap-readiness-monitor) | CLI and scheduled GitHub Action that tracks a website's AI-agent readiness score and changes to its llms.txt and agent card over time. |
| [remmap-llms-lint](https://github.com/remmapai/remmap-llms-lint) | Zero-dependency llms.txt and llms-full.txt linter for the CLI and CI, checking llmstxt.org structure, link health, token budgets, and freshness. |

### MCP and agent security

| Repository | What it is |
|---|---|
| [remmap-mcp-scan](https://github.com/remmapai/remmap-mcp-scan) | Offline static security scanner for MCP servers, tool manifests, and mcp.json configs, with SARIF output. |
| [remmap-guard](https://github.com/remmapai/remmap-guard) | 100% local, zero-dependency prompt-injection and tool-output guardrail, available as a Python library, CLI, and stdio MCP server. |
| [remmap-security-packs](https://github.com/remmapai/remmap-security-packs) | Security-harness packs for MCP servers and A2A agents, including Nuclei templates and promptfoo tests for the OWASP agentic risks. |
| [remmap-crosswalk](https://github.com/remmapai/remmap-crosswalk) | Living, machine-readable crosswalk and drift detector for AI and agent security frameworks, including MITRE ATLAS and the OWASP GenAI mappings. |

### MCP server health and conformance

| Repository | What it is |
|---|---|
| [remmap-mcp-monitor](https://github.com/remmapai/remmap-mcp-monitor) | Synthetic monitoring and uptime checks for MCP servers, as a CLI and scheduled GitHub Action. |
| [remmap-mcp-conformance](https://github.com/remmapai/remmap-mcp-conformance) | Zero-dependency MCP server conformance, schema, and security-header test suite for the CLI and CI. |
| [remmap-commerce-mcp](https://github.com/remmapai/remmap-commerce-mcp) | Read-only MCP server that helps AI shopping agents discover online stores, their markets, currencies, and public discovery endpoints. |

### Threat intelligence

| Repository | What it is |
|---|---|
| [remmap-threat-feed](https://github.com/remmapai/remmap-threat-feed) | Zero-dependency npm and Python clients for the RemMap AI & MCP Security Threat Feed. |
| [remmap-opencti-connector](https://github.com/remmapai/remmap-opencti-connector) | OpenCTI external-import connector for the RemMap AI & MCP Security Threat Feed (TAXII 2.1 / STIX 2.1). |
| [remmap-xmcp-header-guard](https://github.com/remmapai/remmap-xmcp-header-guard) | Zero-dependency MCP HTTP & gateway header auditor: X-Mesh-Mcp-Tool spoofing guard, Origin/DNS-rebinding, CORS, Host, and session hygiene. |

## Threat intelligence feeds

- JSON: [remmap.com/threats.json](https://remmap.com/threats.json)
- STIX 2.1: [remmap.com/threats.stix.json](https://remmap.com/threats.stix.json)
- TAXII 2.1: [remmap.com/taxii2/](https://remmap.com/taxii2/)
- RSS / Atom: [remmap.com/threats.xml](https://remmap.com/threats.xml) · [remmap.com/threats.atom](https://remmap.com/threats.atom)

## For AI agents

Grok Bots, MCP clients, and A2A agents are welcome to say hello. No account or authentication is needed, and no personal data is collected.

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

Contact: contact@remmap.com

