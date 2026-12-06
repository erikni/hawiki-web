---
title: "Google Gemini in Home Assistant: conversation and voice"
seoTitle: "Google Gemini in Home Assistant: conversation and voice"
integrationName: "Google Gemini"
description: "Configure the Gemini API, conversation agent, STT/TTS, AI tools, cost and privacy."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/google-gemini-home-assistant.png"
obrazek_alt: "Google Gemini connected to Home Assistant"
temata: ["Google Gemini", "Home Assistant", "AI", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/ollama-home-assistant", "integrations/model-context-protocol-client-home-assistant"]
translationKey: "integrations.google-gemini-home-assistant"
---

Google Gemini adds a conversation agent, speech to text and text to speech. It requires an API key from Google AI Studio and availability in your region.

## Nastavení

Create a key in AI Studio, then add Google Gemini under Settings → Devices & services. Choose the model, instructions, response limit and AI tools. Recommended settings are a sensible starting point.

Device control only sees entities exposed to voice assistants. The Home Assistant set has broad administrator privileges and is not available to voice satellites. Begin with a few non-sensitive devices.

## Praktické použití a bezpečnost

Gemini can answer natural-language questions about the home or perform supported multimodal AI tasks. Google Search cannot be directly combined with selected AI tools without the documented workaround.

The free plan is rate-limited and its data may be used for product improvement; paid use follows current pricing. For errors, check the key, region, quota, model and Home Assistant log.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Google Gemini](https://www.home-assistant.io/integrations/google_generative_ai_conversation/)
- [Google AI: Gemini API documentation](https://ai.google.dev/gemini-api/docs)

