---
title: "Home Assistant Cloud (Link): remote access and voice"
seoTitle: "Home Assistant Cloud (Link): remote access and voice"
integrationName: "Home Assistant Cloud"
description: "Nabu Casa subscription for secure remote access, Alexa, Google Home, voice services and offsite backups."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/home-assistant-cloud-home-assistant.png"
obrazek_alt: "Home Assistant Cloud connected to Home Assistant"
temata: ["Home Assistant Cloud", "Home Assistant", "Cloud", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/ollama-home-assistant", "integrations/model-context-protocol-client-home-assistant"]
translationKey: "integrations.home-assistant-cloud-home-assistant"
---

The service formerly known as Home Assistant Cloud is called Home Assistant Link in current documentation. It connects a local installation to secure remote access, Alexa and Google Home, cloud STT/TTS, webhooks and offsite backup storage.

## Nastavení

The integration is part of default_config. Open Home Assistant Link in Settings, create or sign in to a Nabu Casa account, and start a trial or subscription. Check current pricing on the Nabu Casa website.

The remote URL avoids manual port forwarding. Still protect the account with a strong password and multi-factor authentication. Expose only selected devices to Alexa and Google Home.

## Praktické použití a bezpečnost

Useful scenarios include remote access without maintaining a VPN and a cloud voice pipeline for limited hardware. The cloud.remote_connect and cloud.remote_disconnect actions can toggle remote access in automations.

If connection fails, check subscription status, internet access, system time and sign-in. A cloud outage does not stop local automations, but remote and cloud voice services can become unavailable.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Home Assistant Link](https://www.home-assistant.io/integrations/cloud/)
- [Nabu Casa: Home Assistant Cloud](https://www.nabucasa.com/)

