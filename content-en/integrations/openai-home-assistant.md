---
title: "OpenAI in Home Assistant: conversation, tasks and voice"
seoTitle: "OpenAI and Home Assistant: AI agent, STT and TTS"
integrationName: "OpenAI"
description: "Configure OpenAI in Home Assistant, understand paid API use, control costs, and limit AI tool permissions."
cas: "12 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/openai-home-assistant.png"
obrazek_alt: "Voice AI assistant working with selected smart-home devices"
temata: ["OpenAI", "Assist", "AI", "Voice", "Privacy"]
related: ["integrations/model-context-protocol-server-home-assistant", "integrations/model-context-protocol-client-home-assistant", "integrations/piper-home-assistant"]
translationKey: "integrations.openai-home-assistant"
---

The **OpenAI** integration adds conversation agents, AI tasks, speech to text and text to speech to Home Assistant. It uses the official paid OpenAI API rather than a ChatGPT subscription. Create an API key, enable billing and set a spending limit; prices depend on the model and can change.

## Setup and permissions

Create a separate Home Assistant API key in the OpenAI platform and choose a sensible budget limit. Then go to **Settings → Devices & services → Add integration → OpenAI** and enter the key. The integration does not support arbitrary OpenAI-compatible endpoints; those require a different integration.

For a conversation agent, select the model, token limit and AI tools. **Device control** only sees entities exposed to voice assistants. The broader **Home Assistant** set offers administrative capabilities and is restricted to administrators. Start with a few non-sensitive entities and minimum permissions.

Assign the agent to an Assist voice pipeline if required. STT, conversation and TTS are separate stages, each with its own model and cost. A concise system prompt and limited history can reduce usage. For sensitive actions, do not treat a model response as proof that something happened; inspect the entity or action result.

## Cost, data and troubleshooting

Requests leave the home network and can contain text, voice transcripts or the state of exposed entities. Avoid exposing locks, alarms, cameras and personal data without a clear need. Request storage is disabled by default in the integration, but review current OpenAI policies and your settings.

If a request fails, check billing, limits, key validity, model availability and the Home Assistant log. This guide is based on documentation and does not test a particular paid account.

## Sources

- [Home Assistant: OpenAI](https://www.home-assistant.io/integrations/openai_conversation/)
- [OpenAI: API keys](https://platform.openai.com/api-keys)
- [OpenAI: API pricing](https://openai.com/api/pricing/)
