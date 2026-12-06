---
title: "MCP Server in Home Assistant: safe tools for AI"
seoTitle: "Use Home Assistant as an MCP server for AI apps"
integrationName: "Model Context Protocol Server"
description: "Expose selected Home Assistant tools to an MCP client while limiting permissions, entities and write access."
cas: "12 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/model-context-protocol-server-home-assistant.png"
obrazek_alt: "Home Assistant securely provides selected tools to an external AI assistant"
temata: ["MCP", "AI", "Security", "Assist", "Tools"]
related: ["integrations/model-context-protocol-client-home-assistant", "integrations/openai-home-assistant", "integrations/ollama-home-assistant"]
translationKey: "integrations.model-context-protocol-server-home-assistant"
---

The **Model Context Protocol Server** integration lets an external AI application use selected Home Assistant tools through the open MCP standard. Depending on permissions, a client can read state or control the home. This is a powerful interface, not a routine device integration.

## Tool choice and setup

Add it from **Settings → Devices & services → Add integration → Model Context Protocol Server**. Available addresses are also listed under **Settings → System → AI**. The main endpoint is `/api/mcp`; Device control is available at `/api/mcp/assist`.

**Device control** only sees entities exposed to voice assistants. The **Home Assistant** tool set can provide broad administrative features involving entities, history, automations, configuration and integrations, and requires an administrator. The main URL may expose all sets by default, so review the selection before connecting a client. Enable read-only mode when the client does not need to make changes.

A cloud client needs secure remote access. Do not forward an unprotected port to the internet. Use supported HTTPS access and a separate account with minimum rights. Expose only the entities the AI genuinely needs.

## A safe first test

Start with Device control, one non-sensitive entity and a read-only status request. Only then try a reversible action such as a test lamp. Do not enable administrative tools merely for convenience or send a long-lived token through an untrusted channel.

If connection fails, check the exact URL, HTTPS, authentication and client reachability. Missing devices usually point to Assist exposure settings. This guide is documentation-based; the administrator remains responsible for the security of a deployment.

## Sources

- [Home Assistant: MCP Server](https://www.home-assistant.io/integrations/mcp_server/)
- [Home Assistant developer documentation: LLM and MCP](https://developers.home-assistant.io/docs/core/llm/)
- [Model Context Protocol: security](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)
