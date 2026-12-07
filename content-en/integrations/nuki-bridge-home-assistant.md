---
title: "Nuki Bridge in Home Assistant: setup and use"
seoTitle: "Nuki Bridge in Home Assistant: setup and use"
integrationName: "Nuki Bridge"
description: "Nuki Bridge uses the bridge's local HTTP API for supported locks and openers. Home Assistant commands remain local, although the wider Nuki ecosystem can also use cloud services."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/nuki-bridge-home-assistant.png"
obrazek_alt: "Nuki Bridge connected to Home Assistant"
temata: ["Nuki Bridge", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/matter-home-assistant", "integrations/mqtt-home-assistant", "integrations/home-assistant-cloud-home-assistant"]
translationKey: "integrations.nuki-bridge-home-assistant"
---

Nuki Bridge uses the bridge's local HTTP API for supported locks and openers. Home Assistant commands remain local, although the wider Nuki ecosystem can also use cloud services.

## Setup and capabilities

Enable the bridge HTTP API in the Nuki app and obtain a token. Add Nuki in Home Assistant with the bridge address and token, and reserve the address in the router.

The lock can expose state, battery and supported lock actions; Opener has its own modes. Events and entities depend on model and firmware. The token authorizes sensitive commands, so protect it.

## Use, security and troubleshooting

Useful automations warn about low battery or an unlocked door after departure. Automatic unlocking should require several conditions and never rely on an easily spoofed presence signal alone.

For failures, check Bluetooth range between bridge and lock, IP, HTTP API, token and firmware. Newer products may offer HomeKit or Matter, so compare local functions first.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Nuki Bridge](https://www.home-assistant.io/integrations/nuki/)
- [Nuki: Bridge HTTP API](https://developer.nuki.io/page/nuki-bridge-http-api-1-13/4/)

