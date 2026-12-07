---
title: "Google Cloud in Home Assistant: STT and TTS"
seoTitle: "Google Cloud in Home Assistant: STT and TTS"
integrationName: "Google Cloud"
description: "Connect Google Cloud Speech with a service account, configure voices and protect the credential JSON file."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/google-cloud-home-assistant.png"
obrazek_alt: "Google Cloud connected to Home Assistant"
temata: ["Google Cloud", "Home Assistant", "Cloud", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/ollama-home-assistant", "integrations/model-context-protocol-client-home-assistant"]
translationKey: "integrations.google-cloud-home-assistant"
---

Google Cloud provides cloud speech-to-text and text-to-speech services for Assist pipelines. It requires a Google Cloud project, billing, enabled Speech APIs and a service-account JSON key.

## Nastavení

Create a project, enable Text-to-Speech or Speech-to-Text as required, create a service account and download its JSON key. Upload the key when adding Google Cloud under Settings → Devices & services.

For TTS choose language, voice, speed, pitch and format. Configure STT language and supported parameters from the documentation. Chirp 3 HD voices can stream sentence by sentence to reduce perceived latency.

## Praktické použití a bezpečnost

Typical uses are spoken announcements and cloud recognition in an Assist pipeline. Text or audio leaves the home and usage is billed according to current pricing.

Treat the JSON key as a secret: never email or commit it, and revoke it after a leak. For errors, check enabled APIs, billing, permissions, quotas, language and internet access.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Google Cloud](https://www.home-assistant.io/integrations/google_cloud/)
- [Google Cloud: Speech documentation](https://cloud.google.com/speech-to-text/docs)

