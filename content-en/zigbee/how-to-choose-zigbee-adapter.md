---
title: "How to choose the right Zigbee adapter for Home Assistant"
seoTitle: "How to choose a Zigbee coordinator for ZHA or Zigbee2MQTT"
description: "USB or Ethernet, ZHA or Zigbee2MQTT: how to choose a coordinator and avoid common shortcuts."
cas: "5 min read"
obtiznost: "Beginner"
kontrola_zdroju: "2026-12-20"
stav: "Based on documentation"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT", "Hardware"]
obrazek: "/assets/images/zigbee-adapter-vyber.png"
obrazek_alt: "A USB Zigbee radio and an Ethernet-connected coordinator beside a home server."
translationKey: "zigbee.choose-adapter"
---

## The adapter coordinates your network

A Zigbee adapter connected to Home Assistant normally acts as the coordinator. It creates the network and connects it to ZHA or Zigbee2MQTT. Do not choose one from a shop's range claim alone. Start with software support, connection type and maintenance.

First decide between [ZHA and Zigbee2MQTT](/zigbee/zha-vs-zigbee2mqtt/). Their supported-radio lists differ and may require specific firmware. Buy the exact model and revision documented by your chosen software.

## USB or network connection

A **USB coordinator** is simple and connects directly to the Home Assistant host. Use a good extension cable to move the radio away from USB 3.0 ports, drives and metal cases. A future host move also has to preserve access to the serial device.

A **network coordinator** can be placed where radio coverage is better. Prefer stable wired Ethernet. Zigbee2MQTT does not recommend serial transport over Wi-Fi because it can be unreliable. Confirm that your software supports the adapter's network mode and that the coordinator does not depend on a weak wireless link.

## Check before buying

- **Support:** the exact adapter must appear in current ZHA or Zigbee2MQTT documentation.
- **Chip and firmware:** a similar product name is not enough; revision and firmware matter.
- **Connection:** plan the USB port and cable, or Ethernet and power.
- **Backup and migration:** learn how the solution backs up the network and changes radios.
- **Placement:** keep the coordinator away from Wi-Fi, USB 3.0 and large metal objects.

For a new ZHA network, Home Assistant recommends its Connect ZBT-2. That is not a universal answer for Zigbee2MQTT or a reason to replace a stable coordinator. Documented support for your setup remains the deciding factor.

## Avoid misleading shortcuts

Do not buy a radio only because it mentions both Zigbee and Thread. One radio should generally not run both networks at once; multiprotocol adds complexity and is not the recommended Home Assistant path. Plan separate radios for separate networks.

A larger antenna does not solve everything either. Zigbee is two-way, and a small battery sensor still has to answer. Reliability comes from good placement, suitable channels and a [mesh with routers](/zigbee/how-zigbee-mesh-works/).

## Sources

- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Connect ZBT-2](https://www.home-assistant.io/connect/zbt-2/)
- [Zigbee2MQTT: Supported adapters](https://www.zigbee2mqtt.io/guide/adapters/)
- [Zigbee2MQTT: Adapter FAQ](https://www.zigbee2mqtt.io/guide/faq/)
