---
title: "Google Translate TTS in Home Assistant: simple announcements"
seoTitle: "Google Translate TTS in Home Assistant: simple announcements"
integrationName: "Google Translate text-to-speech"
description: "This integration converts text to speech through the online Google Translate service. It needs no personal API key, but requires internet access and is not a guaranteed paid cloud API."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/google-translate-tts-home-assistant.png"
obrazek_alt: "Google Translate text-to-speech connected to Home Assistant"
temata: ["Google Translate text-to-speech", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/mqtt-home-assistant", "integrations/matter-home-assistant"]
translationKey: "integrations.google-translate-tts-home-assistant"
---

This integration converts text to speech through the online Google Translate service. It needs no personal API key, but requires internet access and is not a guaranteed paid cloud API.

## Setup and capabilities

Add it under Settings → Devices & services and choose the default language. Select its TTS entity and a media player in an Assist pipeline or tts.speak action.

Supported languages and voice behavior can change. Home Assistant may cache generated audio, and the player must be able to reach the Home Assistant media URL.

## Use, privacy and troubleshooting

Use it for short door or appliance announcements. Text is sent to Google, so avoid sensitive details and private messages.

If playback is silent, check internet access, language, volume and media URL reachability. Consider Piper for local speech or Google Cloud TTS for a contracted API.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Google Translate TTS](https://www.home-assistant.io/integrations/google_translate/)
- [Google: Translate](https://translate.google.com/)

