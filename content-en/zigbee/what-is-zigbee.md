---
title: "What is Zigbee and why is it used in smart homes?"
seoTitle: "What is Zigbee and how does it work with Home Assistant?"
description: "A plain-language guide to Zigbee coordinators, routers and end devices, plus what you need for Home Assistant."
cas: "4 min read"
obtiznost: "Beginner"
kontrola_zdroju: "2026-12-20"
stav: "Based on documentation"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT"]
obrazek: "/assets/images/zigbee-co-je-zigbee.png"
obrazek_alt: "A smart home where a coordinator connects Zigbee plugs, lights and sensors."
translationKey: "zigbee.what-is-zigbee"
---

## A wireless network for small devices

Zigbee is a wireless communication technology designed mainly for smart homes. Motion sensors, buttons, plugs, bulbs and radiator valves can use it. These devices communicate on their own local network and normally do not connect directly to your home Wi-Fi.

With Home Assistant, control can stay inside your home. You need a Zigbee coordinator and software that manages the network. Home Assistant includes ZHA, while Zigbee2MQTT is a popular standalone alternative. The Zigbee name alone does not guarantee that every feature of a particular product works with both systems.

## Three roles in one network

Every Zigbee network has one **coordinator**. It creates the network and provides the connection to Home Assistant. The coordinator is usually a USB or network adapter.

**Routers** relay messages for other devices and extend coverage. Mains-powered plugs and bulbs often act as routers, but this is not guaranteed for every product. **End devices** talk through the coordinator or a router and usually do not relay other traffic. Most battery sensors and buttons are end devices; they can sleep to save energy.

Routers form the mesh, so every device does not need a direct link to the coordinator. Read [How a Zigbee mesh works](/zigbee/how-zigbee-mesh-works/) for the practical details.

## Zigbee is not Matter or Thread

Zigbee, Thread and Wi-Fi describe communication networks, while Matter is an application standard. A Zigbee sensor does not become a Matter device when you replace the adapter. Some bridges can expose their Zigbee products to another platform, but the bridge performs that translation.

Zigbee commonly uses the 2.4 GHz band alongside Wi-Fi and Bluetooth. Poor coordinator placement or overlapping channels can cause interference. That does not make Zigbee inherently unreliable: radio placement and network design matter.

## What Home Assistant needs

To run your own Zigbee network, choose a supported coordinator, select ZHA or Zigbee2MQTT, and start with one compatible device. Check the exact model in the documentation for your chosen system before buying; a logo on the box is not enough. Continue with [Setting up Zigbee in Home Assistant](/zigbee/setup-zigbee-home-assistant/).

## Sources

- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Zigbee2MQTT: Zigbee network](https://www.zigbee2mqtt.io/advanced/zigbee/01_zigbee_network.html)
