---
title: "How to resolve Zigbee interference"
seoTitle: "Zigbee and Wi-Fi interference: channels and placement"
description: "A practical process for Zigbee dropouts: move the coordinator, inspect Wi-Fi channels and change one thing at a time."
cas: "5 min read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-20"
stav: "Based on documentation"
sourceType: "official-docs"
temata: ["Zigbee", "Wi-Fi", "Interference", "ZHA", "Zigbee2MQTT"]
obrazek: "/assets/images/zigbee-ruseni.png"
obrazek_alt: "Separating a Zigbee coordinator from a Wi-Fi router and computer to reduce radio interference."
translationKey: "zigbee.interference"
---

## Why interference happens

Smart-home Zigbee normally uses the 2.4 GHz band, which is also home to Wi-Fi, Bluetooth and other electronics. The sensor may not be the problem: the coordinator could be too close to a Wi-Fi router, USB 3.0 port, drive or computer.

Symptoms include intermittent dropouts, slow responses or distant devices going offline. A weak battery or missing mesh router can look the same. Before changing channels, determine whether the issue affects one device, one part of the home or the whole network.

## Start with coordinator placement

Put a USB coordinator on a good extension cable, away from the computer, USB 3.0 devices and Wi-Fi access point. Do not hide it in a metal cabinet or behind a large appliance. For a network coordinator, stable wired Ethernet is preferable to Wi-Fi, avoiding another unreliable radio link between the adapter and Home Assistant.

Observe the network after moving it. A sleeping battery sensor may not report immediately. If only a distant area remains unreliable, add an always-powered Zigbee router between it and the rest of the mesh.

## Check Wi-Fi overlap

Zigbee and Wi-Fi use different channel numbers, so matching numbers do not avoid interference. Home Assistant lists Zigbee channels 15, 20 and 25 as good interoperability choices, but the final choice depends on nearby Wi-Fi and your devices.

Changing the 2.4 GHz Wi-Fi channel is usually safer first. A Zigbee channel change can require devices to reconnect, and some older or non-standard products may need pairing again. Check the procedure for ZHA or Zigbee2MQTT and make a current backup before proceeding.

## Change one thing at a time

1. Replace the problem device's battery and check powered routers.
2. Move the coordinator away from interference.
3. Find out whether the problem follows a location.
4. Add a router only where coverage needs it.
5. Plan a Wi-Fi or Zigbee channel change last.

Several major changes at once hide what fixed the issue and can create new problems. Treat signal readings and maps as clues; reliable operation is the real goal.

## Sources

- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant Connect ZBT-2](https://connectzbt2.home-assistant.io/)
- [Zigbee2MQTT: FAQ](https://www.zigbee2mqtt.io/guide/faq/)
