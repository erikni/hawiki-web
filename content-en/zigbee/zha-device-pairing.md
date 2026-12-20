---
title: "How to pair a Zigbee device with ZHA"
seoTitle: "How to pair a Zigbee device with ZHA step by step"
description: "A practical ZHA pairing process, correct device reset and what to do when Home Assistant finds nothing."
cas: "5 min read"
obtiznost: "Beginner"
kontrola_zdroju: "2026-12-20"
stav: "Based on documentation"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Pairing", "Integration"]
obrazek: "/assets/images/zigbee-parovani-zha.png"
obrazek_alt: "Resetting a sensor, discovery by the coordinator and a successful Zigbee join."
translationKey: "zigbee.zha-pairing"
---

## What pairing does

Pairing allows a new device to join your Zigbee network. ZHA permits joining for a limited time, and a device in pairing mode searches for the network. Home Assistant then discovers its available functions and creates a device and entities.

A Zigbee device can belong to only one network. If it was connected to another bridge or an old installation, it usually needs a factory reset. The exact action varies: one product uses a long button press, another a power sequence. Follow the manual for the exact model.

## Pairing step by step

1. Put the device in its intended location and check its battery or power.
2. In Home Assistant, open **Settings → Devices & services → Zigbee**.
3. Select the option to add a device. ZHA starts searching for devices that can join.
4. Factory-reset the device and activate pairing mode according to its manual.
5. Once found, allow the interview to finish. Give the device a clear name and assign an area.
6. Open its entities and test the function you need.

Pairing close to the coordinator can help with a difficult product, but normal devices are best added where they will operate. ZHA then sees the real surrounding routers. If the final location is out of range, improve the [Zigbee mesh](/zigbee/how-zigbee-mesh-works/) first.

## When ZHA finds nothing

Repeat the factory reset and confirm that the device's indicator really shows pairing mode. Replace the battery or briefly remove power. Also check that the old bridge has not kept the device connected.

If the device appears only partly, let the interview finish. Some battery devices fall asleep during setup; their documentation may tell you how to keep them awake. Do not copy a generic sequence of button presses—use the instructions for that exact model.

For recurring issues, check model support and diagnostics in ZHA. A Zigbee logo does not guarantee every feature. ZHA also uses “quirks” for non-standard behaviour, so a Home Assistant update can change support. Make a backup and do not start an update in the middle of pairing.

## After a successful join

Give the device a useful name, assign an area and verify real state changes. Build an automation only after the device is stable. When removing it, use ZHA's removal process and factory-reset it if it will join another network.

## Sources

- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [ZHA Device Handlers](https://github.com/zigpy/zha-device-handlers)
