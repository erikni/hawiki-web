---
title: "How to set up Zigbee in Home Assistant"
seoTitle: "How to set up Zigbee in Home Assistant step by step"
description: "From choosing a coordinator and ZHA or Zigbee2MQTT to adding your first device and checking the connection."
cas: "5 min read"
obtiznost: "Beginner"
kontrola_zdroju: "2026-12-20"
stav: "Based on documentation"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT", "Integration"]
obrazek: "/assets/images/zigbee-zprovozneni-home-assistant.png"
obrazek_alt: "Three setup stages: Home Assistant, a connected Zigbee coordinator and a discovered sensor."
translationKey: "zigbee.setup-home-assistant"
---

## Choose one route first

Home Assistant needs a coordinator and network-management software for its own Zigbee network. **ZHA** is the simplest starting point because it is built into Home Assistant. **Zigbee2MQTT** is a separate service and also needs an MQTT broker. Both are valid, but they cannot control the same coordinator at the same time.

Check support for the exact adapter and devices before buying. If needed, start with [How to choose a Zigbee adapter](/zigbee/how-to-choose-zigbee-adapter/) and [ZHA vs Zigbee2MQTT](/zigbee/zha-vs-zigbee2mqtt/).

## Option A: ZHA

1. Connect a supported coordinator. Put a USB radio on a good extension cable, away from the computer, USB 3.0 devices and the Wi-Fi router.
2. In Home Assistant, open **Settings → Devices & services**. Confirm an automatically discovered adapter, or select **Add integration**, find **Zigbee Home Automation**, and follow the wizard.
3. If discovery cannot do it for you, select the correct serial port and radio type from the adapter documentation.
4. Open the Zigbee integration and add a device. Factory-reset the device and put it in pairing mode according to its manual.

The full process is covered in [Pairing a Zigbee device with ZHA](/zigbee/zha-device-pairing/).

## Option B: Zigbee2MQTT

Zigbee2MQTT requires a supported coordinator, an MQTT broker and the Zigbee2MQTT service. Configure the adapter path and broker connection, start the service, permit joining in its interface, and pair the device. Home Assistant receives entities through the MQTT integration and discovery.

Installation differs between Home Assistant OS, containers and other systems. Follow the current project guide and verify the serial port before starting. ZHA or another service must not use the same port.

## Check the basics

After adding a device, confirm that Home Assistant creates its entities and receives real state changes. Toggle a plug or trigger a sensor. Build automations only after the device itself works reliably.

Pair devices in their intended location where possible. If it is out of range, add mains-powered Zigbee routers first. Do not repair everything after one failure: check power, batteries, interference and router availability. See the [Zigbee best practices](/zigbee/best-practices/) for a stable setup.

## Sources

- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Zigbee2MQTT: Getting started](https://www.zigbee2mqtt.io/guide/getting-started/)
- [Zigbee2MQTT: Home Assistant integration](https://www.zigbee2mqtt.io/guide/usage/integrations/home_assistant.html)
