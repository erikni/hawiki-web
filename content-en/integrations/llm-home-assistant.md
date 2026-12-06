---
title: "LLM in Home Assistant: tools, permissions and safety"
seoTitle: "LLM in Home Assistant: tools, permissions and safety"
integrationName: "LLM"
description: "How Home Assistant provides AI tools to conversation agents and how to separate everyday control from system administration."
cas: "10 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/llm-home-assistant.png"
obrazek_alt: "LLM connected to Home Assistant"
temata: ["LLM", "Home Assistant", "AI", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/ollama-home-assistant", "integrations/model-context-protocol-client-home-assistant"]
translationKey: "integrations.llm-home-assistant"
---

LLM is an internal Home Assistant integration. It loads with default configuration and conversation-agent integrations; it cannot be manually added, removed or configured on its own.

## Nastavení

Device control reads and controls only entities exposed to voice assistants and works for normal users. The Home Assistant set can reach the whole installation, history, logs and configuration, and is restricted to administrators.

Open the individual agent settings and enable only the required AI tool sets. Use a separate everyday assistant with Device control and keep an administrative agent separate.

## Praktické použití a bezpečnost

Useful requests include checking temperature, controlling lights and diagnosing an unavailable integration. Models can misunderstand requests and Home Assistant may not ask for confirmation, so avoid exposing locks, alarms and critical equipment.

An Error preparing LLM API message usually points to the agent or an unsupported tool set. History can also be unavailable when the selected tool or entity does not provide it.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: LLM](https://www.home-assistant.io/integrations/llm/)
- [Home Assistant developers: LLM API](https://developers.home-assistant.io/docs/core/llm/)

