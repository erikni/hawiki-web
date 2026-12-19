---
title: "HomeKit Device in Home Assistant: setup and use"
seoTitle: "HomeKit Device in Home Assistant: setup and use"
integrationName: "HomeKit Device"
description: "HomeKit Device adds accessories designed for Apple HomeKit to Home Assistant. It is the reverse of HomeKit Bridge: Home Assistant receives a device instead of exporting entities to Apple Home."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/homekit-device-home-assistant.png"
obrazek_alt: "HomeKit Device connected to Home Assistant"
temata: ["HomeKit Device", "Home Assistant", "Integrace", "Soukromí", "Bluetooth", "Thread"]
related: ["integrations/matter-home-assistant", "integrations/mqtt-home-assistant", "integrations/home-assistant-cloud-home-assistant"]
translationKey: "integrations.homekit-device-home-assistant"
---

HomeKit Device adds accessories designed for Apple HomeKit to Home Assistant. It is the reverse of HomeKit Bridge: Home Assistant receives a device instead of exporting entities to Apple Home.

## Setup and capabilities

Remove the accessory from its previous controller or put it into pairing mode. Confirm discovery and enter the HomeKit code. Wi‑Fi and Ethernet use the local network; Bluetooth requires working Bluetooth, while Thread needs suitable Thread infrastructure.

Entities depend on the HomeKit services implemented by the product. Protect the pairing code and never expose the accessory directly to the internet. Many products can only be paired to one controller.

## Use, security and troubleshooting

A sensor or outlet can often work locally without a vendor account and participate in automations. For DIRIGERA and other bridges, verify which child devices are actually exported.

If discovery fails, check mDNS, network, Bluetooth range and previous pairing. A reset removes relationships and can change entities, so record automations first.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: HomeKit Device](https://www.home-assistant.io/integrations/homekit_controller/)
- [Apple: HomeKit accessory security](https://support.apple.com/guide/security/homekit-security-sec49613249e/web)

