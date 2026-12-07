---
title: "Alexa Devices in Home Assistant: speakers and sensors"
seoTitle: "Alexa Devices in Home Assistant: speakers and sensors"
integrationName: "Alexa Devices"
description: "The official Alexa Devices integration imports supported Amazon Echo and Alexa devices from an Amazon account. It is a cloud connection and differs from exposing Home Assistant devices to Alexa."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/alexa-devices-home-assistant.png"
obrazek_alt: "Alexa Devices connected to Home Assistant"
temata: ["Alexa Devices", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/mqtt-home-assistant", "integrations/matter-home-assistant"]
translationKey: "integrations.alexa-devices-home-assistant"
---

The official Alexa Devices integration imports supported Amazon Echo and Alexa devices from an Amazon account. It is a cloud connection and differs from exposing Home Assistant devices to Alexa.

## Setup and capabilities

Add Alexa Devices under Settings → Devices & services and complete Amazon sign-in. Devices and entities depend on account region and model; a password change can require reauthentication.

It can expose supported media players, sensors and controls. Do not confuse it with the community Alexa Media Player integration or assume undocumented functions.

## Use, privacy and troubleshooting

Use an Echo in a media dashboard or build an automation around an available sensor. Data and commands pass through Amazon, so protect the account and limit access.

For missing devices, check the region, Alexa app, supported model and reauthentication. Internet or Amazon outages stop updates.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices/)
- [Amazon Alexa: privacy](https://www.amazon.com/alexaprivacy)

