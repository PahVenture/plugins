# Pah Venture Plugins

Official AI agent plugins published by **Pah Venture US, LLC**, bundling operational WhatsApp Business workflow skills with the remote MCP server at `https://messaging.pahventure.com/mcp`.

## Supported Harnesses

| Harness | Package Path | Install / Directory |
| --- | --- | --- |
| **Claude (Web, Desktop, Cowork, Claude Code)** | [`plugins/pahventure-messaging`](./plugins/pahventure-messaging/) | **Live in Claude Directory** ([Connector](https://claude.ai/directory/pahventure-messaging) + Paired Plugin Bundle) |
| **ChatGPT & Codex** | [`codex-plugins/pahventure-messaging`](./codex-plugins/pahventure-messaging/) + [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json) | `codex plugin marketplace add PahVenture/plugins` or Custom MCP (`https://messaging.pahventure.com/mcp`) |
| **Grok Bot / Grok Build** | [`plugins/pahventure-messaging/skills`](./plugins/pahventure-messaging/skills/) | Connect remote MCP `https://messaging.pahventure.com/mcp` + load `SKILL.md` workflows |
| **Hermes Agent (Nous Research)** | [`plugins/pahventure-messaging/skills`](./plugins/pahventure-messaging/skills/) | Add `https://messaging.pahventure.com/mcp` (`auth: "oauth"`) to `~/.hermes/config.yaml` + clone skills into `~/.hermes/skills/` |

## Links

- AI Harnesses Guide: [https://messaging.pahventure.com/en/ai/harnesses/](https://messaging.pahventure.com/en/ai/harnesses/)
- AI Catalog (50 MCP Tools & 5 Skills): [https://messaging.pahventure.com/en/ai/catalog/](https://messaging.pahventure.com/en/ai/catalog/)
- Documentation: [https://messaging.pahventure.com/en/docs/](https://messaging.pahventure.com/en/docs/)
- Support: `messaging-support@pahventure.com`
