---
title: "MCP Client in Home Assistant: external tools for Assist"
seoTitle: "MCP Client and Home Assistant: tools from other services"
integrationName: "Model Context Protocol Client"
description: "Connect a network MCP server to Home Assistant, use OAuth, and safely enable selected tools for an AI agent."
cas: "11 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/model-context-protocol-client-home-assistant.png"
obrazek_alt: "Home Assistant connecting a voice agent to external tools through MCP"
temata: ["MCP", "Assist", "AI", "OAuth", "Tools"]
related: ["integrations/model-context-protocol-server-home-assistant", "integrations/openai-home-assistant", "integrations/ollama-home-assistant"]
translationKey: "integrations.model-context-protocol-client-home-assistant"
---

The **Model Context Protocol Client** integration connects Home Assistant to a network MCP server. A supported AI conversation agent can then use its tools for services such as notes, project tracking or search. Home Assistant is the client here, and tools remain unavailable until you explicitly enable them for an agent.

## Requirements and setup

You need a tool-capable AI agent and a server URL reachable from Home Assistant. Streamable HTTP and the older SSE transport are supported. Home Assistant cannot directly start a command-line server that only offers stdio; a proxy must expose it over the network. MCP supports OAuth, and Home Assistant stores client credentials as Application Credentials when sign-in is required.

Go to **Settings → Devices & services → Add integration → Model Context Protocol Client**, enter the exact MCP URL and complete sign-in. Then open the conversation agent’s settings and enable the new server’s set under AI tools. The agent will not use it before this step.

Home Assistant retrieves the tool list and refreshes it about every 30 minutes. The integration supports MCP tools, but not prompts, resources, sampling or notifications. Confirm that a candidate server provides tools at the network endpoint you enter.

## Security and troubleshooting

Every enabled tool expands what a model can read or change. Connect trusted servers only, prefer OAuth and minimum scopes, and begin with reversible tasks. Never expose a local server publicly without authentication and HTTPS.

A missing Tools capability error usually means the wrong URL or a server without tools. If the agent cannot see tools, check that its AI-tool setting is enabled and allow time for refresh. This guide is documentation-based and is not a security audit of a particular server.

## Sources

- [Home Assistant: MCP Client](https://www.home-assistant.io/integrations/mcp/)
- [Model Context Protocol: architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol: authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization)
