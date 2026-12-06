---
title: "Piper in Home Assistant: local text to speech"
seoTitle: "Piper and Home Assistant: private local speech"
integrationName: "Piper"
description: "Run Piper text to speech through Wyoming, choose a voice, use it in Assist, and understand hardware needs."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/piper-home-assistant.png"
obrazek_alt: "Home voice assistant converting text to speech on the local network"
temata: ["Piper", "Assist", "Text to speech", "Wyoming", "Privacy"]
related: ["integrations/openai-home-assistant", "integrations/ollama-home-assistant", "integrations/mqtt-home-assistant"]
translationKey: "integrations.piper-home-assistant"
---

**Piper** converts text into speech locally. In Home Assistant it is a virtual integration provided by Wyoming Protocol: the Piper server can run as an add-on or on another computer on the local network. Text need not be sent to a cloud speech service.

## Installation and setup

On Home Assistant OS, install the official Piper add-on, start it and choose a voice. Its Wyoming service is normally discovered under **Settings → Devices & services**. If it runs elsewhere, add Wyoming Protocol manually and enter the server host and port.

Select Piper as text to speech in an Assist voice pipeline. Voices have specific languages and quality levels; match the model to the text language. Higher-quality models generally need more memory and processing time, so test a lighter voice and short phrases on limited hardware.

Output can go to a voice satellite or supported media player. Useful announcements include an open door, finished appliance or home summary. Avoid speaking sensitive information where other people may hear it.

## Privacy and troubleshooting

Local speech synthesis does not make the entire pipeline local: speech recognition or the conversation agent may still use the cloud. Check every pipeline component separately and never expose the Wyoming server directly to the internet.

If a voice is missing, verify that the add-on is running, the model is downloaded and the pipeline language matches. Broken audio or long delays usually point to limited compute or network performance. This guide is documentation-based, not a benchmark of every device.

## Sources

- [Home Assistant: Piper](https://www.home-assistant.io/integrations/piper/)
- [Home Assistant: Wyoming Protocol](https://www.home-assistant.io/integrations/wyoming/)
- [Piper project and voice models](https://github.com/rhasspy/piper)
