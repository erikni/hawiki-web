---
title: "How a Zigbee mesh network works"
seoTitle: "How a Zigbee mesh works and how to improve its range"
description: "Coordinators, routers and battery devices: learn how Zigbee finds a path and how to expand the network sensibly."
cas: "4 min read"
obtiznost: "Beginner"
kontrola_zdroju: "2026-12-20"
stav: "Based on documentation"
sourceType: "official-docs"
temata: ["Zigbee", "Mesh", "ZHA", "Zigbee2MQTT"]
obrazek: "/assets/images/zigbee-mesh.png"
obrazek_alt: "A home with a Zigbee coordinator, routers and sensors connected as a mesh."
translationKey: "zigbee.mesh-network"
---

## A network without a direct path

A Zigbee mesh lets a message between a sensor and the coordinator travel through other devices. A larger home does not have to rely on one powerful transmitter. The network finds an available route through devices that can relay traffic.

One **coordinator** creates the network. **Routers** extend coverage and forward traffic; these are often mains-powered plugs or bulbs. **End devices** are commonly battery powered and sleep to save energy, so they generally do not carry other devices' messages.

## How routes are formed

When a device joins, it becomes part of that Zigbee network. Routers keep information about neighbours, and the network can find another path when conditions change. This may not happen immediately. After moving a device or adding a router, allow time and observe it during normal use.

The network map in ZHA or Zigbee2MQTT is a helpful diagnostic view, not an exact live forecast of every message. Links and signal values can change. One low value does not prove a fault; reliable reports and commands are what matter.

## Expanding the mesh

Start with a coordinator away from interference. Add supported mains-powered routers across the home without large gaps, then pair battery sensors in their final positions. A single router beside the coordinator helps less than a sensible chain towards a room behind several thick walls.

Be careful with bulbs controlled by a normal wall switch. Cutting power also removes their routing function, and devices using that path may temporarily lose contact. Always-powered plugs are often better backbone devices.

## What a mesh cannot fix

A mesh does not replace a suitable channel, a supported adapter or good coordinator placement. Metal cabinets, reinforced concrete, USB 3.0 and nearby Wi-Fi can still degrade the link. Do not assume every mains-powered device routes traffic or works equally well with products from other vendors.

When problems occur, identify which devices fail and what they share. Change placement or add one router instead of rebuilding everything at once. Continue with [How to resolve Zigbee interference](/zigbee/zigbee-interference/).

## Sources

- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Zigbee2MQTT: Zigbee network](https://www.zigbee2mqtt.io/advanced/zigbee/01_zigbee_network.html)
