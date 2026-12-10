---
title: "Anthropic in Home Assistant: Claude as a conversation agent"
seoTitle: "Anthropic Claude and Home Assistant: AI assistant setup"
integrationName: "Anthropic"
description: "Connect the paid Anthropic API, select Claude as an Assist agent and restrict which devices the AI may read and control."
cas: "12 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/anthropic-home-assistant.png"
obrazek_alt: "A conversational AI agent connected to a restricted set of smart-home devices"
temata: ["Anthropic", "Claude", "Assist", "Conversation agent", "Privacy"]
related: ["integrations/openai-home-assistant", "integrations/google-gemini-home-assistant", "integrations/ollama-home-assistant"]
translationKey: "integrations.anthropic-home-assistant"
---

The **Anthropic** integration adds conversation agents and AI task entities powered by Claude models. An agent can answer questions about the home and, when allowed, control devices. Requests are processed in Anthropic’s cloud, and API use is billed separately from any Claude web-app subscription.

## API key and setup

Create an Anthropic account, enable billing and generate a dedicated API key in the portal. Set a spending limit and monitor usage. Never publish the key, and revoke it if exposure is suspected.

Open **Settings → Devices & services → Add integration → Anthropic**, enter the API key and finish setup. Then create or edit an Assist pipeline under **Voice assistants** and select the Anthropic agent. Model, maximum tokens and other options should follow the current integration menu; model names can change over time.

## Restrict home access

Claude controls Home Assistant through the Device control tool set. Expose only the entities it genuinely needs. Start with a few lights and non-sensitive sensors. Locks, garage doors, alarms, cookers and high heating limits are poor first experiments.

Home Assistant checks its own sentence triggers before the agent. A match can answer without sending a request to Claude. Direct `conversation.process` calls and follow-up answers do not use that check, so test the same path that the household will use.

- Ask for a natural-language summary of temperatures and open windows.
- Let a “prepare the living room for a film” request use an exposed scene and lights after testing the scene manually.

## Cost, privacy and troubleshooting

The prompt, context and required entity states are sent to Anthropic. Do not expose sensitive entity names or values, and never make an AI agent the only safety layer. It can misunderstand a request or fail to complete an action; use deterministic Home Assistant automations for critical behavior.

For setup errors, check the key, active billing and selected-model availability. Truncated replies can indicate a token limit. If the agent claims an action without a device change, verify entity exposure, domain support and the integration log. Review costs regularly in the Anthropic portal.

## Sources

- [Home Assistant: Anthropic integration](https://www.home-assistant.io/integrations/anthropic/)
- [Anthropic Claude Platform documentation](https://platform.claude.com/docs/en/home)
