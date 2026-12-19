---
type: hub
title: "Thread in Home Assistant"
seoTitle: "Thread in Home Assistant: networks, border routers and Matter"
description: "Learn what Thread is, why it needs a border router, how it relates to Matter, and what to check before adding a device."
kontrola_zdroju: "2026-12-18"
translationKey: "thread.index"
---

## Thread is a network technology

Thread is a low-power wireless network based on IPv6. Devices can form a mesh in which mains-powered nodes relay messages and battery devices can sleep most of the time. Thread defines how data is carried; it does not by itself define the functions of a light, lock or sensor.

This is why **Thread is not the same as Matter**. Matter is an application standard that can use Thread, Wi‑Fi or Ethernet. Some Thread devices do not use Matter. Always check both labels before buying.

## What a Thread border router does

A Thread border router connects the Thread network to the normal home IP network. It is not the same as a proprietary hub that translates one protocol into another. A supported smart speaker, router, or Home Assistant with suitable radio hardware and software can provide the border-router function.

Home Assistant can display Thread networks and manage their credentials. The Thread integration alone does not replace a radio or border router. Multiple Thread-capable products also do not automatically form one network: different providers can create networks with separate credentials.

## What Matter over Thread requires

A Matter-over-Thread device needs a working Matter integration, Matter Server, a phone with the Companion app and an available Thread border router. Home Assistant needs the credentials for the network that will receive the device. Thread relies on IPv6 and local discovery, so inappropriate isolation, VLAN or multicast filtering can disrupt commissioning.

A Matter-over-Wi‑Fi device does not require a Thread border router. Conversely, a Thread radio without Matter Server is not sufficient to control a Matter device.

## Where to start

Open **Settings → Connectivity → Thread** to see whether Home Assistant already detects Thread networks and border routers. To create a border router with Connect ZBT‑2 or another supported radio, follow the documentation for that exact device and OpenThread Border Router. A radio configured for Zigbee generally cannot be used for Thread at the same time.

If something fails, first check the preferred Thread network, border-router availability on the home network and working IPv6 on Home Assistant. Only then repeatedly reset and recommission the device.

## Sources

- [Home Assistant: Thread](https://www.home-assistant.io/integrations/thread/)
- [Thread Group: what is Thread](https://threadgroup.org/what-is-thread/overview)
