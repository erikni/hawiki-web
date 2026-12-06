---
title: "IKEA TRÅDFRI in Home Assistant: lights through the gateway"
seoTitle: "IKEA TRÅDFRI in Home Assistant: lights through the gateway"
integrationName: "IKEA TRÅDFRI"
description: "The integration connects the older TRÅDFRI gateway over the local network. Normal control is local and does not require an account or cloud service."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/ikea-tradfri-home-assistant.png"
obrazek_alt: "IKEA TRÅDFRI connected to Home Assistant"
temata: ["IKEA TRÅDFRI", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/mqtt-home-assistant", "integrations/matter-home-assistant"]
translationKey: "integrations.ikea-tradfri-home-assistant"
---

The integration connects the older TRÅDFRI gateway over the local network. Normal control is local and does not require an account or cloud service.

## Setup and capabilities

Connect the gateway, reserve its address and locate the security code on its label. Confirm discovery or add the integration manually and enter the code.

Lights and outlets are the main supported devices. Remotes and some sensors may create direct TRÅDFRI bindings without appearing as full Home Assistant entities.

## Use, privacy and troubleshooting

Useful routines include an evening scene and all-off when leaving. Never expose the gateway to the internet and protect its code. DIRIGERA uses alternatives such as HomeKit Device or Matter.

If unavailable, check its address, power and network reachability. A reset requires pairing again. For a new installation, compare DIRIGERA, ZHA and Zigbee2MQTT.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: IKEA TRÅDFRI](https://www.home-assistant.io/integrations/tradfri/)
- [IKEA: smart lighting support](https://www.ikea.com/us/en/customer-service/product-support/smart-lighting/)

