---
title: "ESPHome in Home Assistant: setup and use"
seoTitle: "ESPHome in Home Assistant: setup and use"
integrationName: "ESPHome"
description: "ESPHome connects ESPHome firmware devices through the local native API. The integration is not the same as ESPHome Device Builder, which creates and installs firmware."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/esphome-home-assistant.png"
obrazek_alt: "ESPHome connected to Home Assistant"
temata: ["ESPHome", "Home Assistant", "Integrace", "Soukromí", "Bluetooth", "Wi-Fi"]
related: ["integrations/matter-home-assistant", "integrations/mqtt-home-assistant", "integrations/home-assistant-cloud-home-assistant"]
translationKey: "integrations.esphome-home-assistant"
---

ESPHome connects ESPHome firmware devices through the local native API. The integration is not the same as ESPHome Device Builder, which creates and installs firmware.

## Setup and capabilities

Devices are often discovered automatically. For manual setup enter the host and API encryption key from the device configuration. Keep recommended encryption enabled and never publish real secrets.

Sensors, lights, switches, updates and other entities follow the firmware components. Devices can work without internet. Bluetooth proxy extends Home Assistant Bluetooth coverage but needs a well-designed proxy network.

## Use, security and troubleshooting

Build a custom temperature sensor or relay controller and use it in local automations. Updates and logs aid diagnosis, but only update remotely with stable power.

If unavailable, check DNS or IP, native API port, key, Wi‑Fi and device logs. A name change can change the address; reserve DHCP and never expose the API publicly.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: ESPHome](https://www.home-assistant.io/integrations/esphome/)
- [ESPHome: native API](https://esphome.io/components/api/)

