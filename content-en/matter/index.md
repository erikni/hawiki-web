---
type: hub
title: "Matter in Home Assistant"
seoTitle: "Matter in Home Assistant: Wi‑Fi, Thread and multi-admin"
description: "Learn what Matter provides, what Matter over Wi‑Fi or Thread requires, and how to add devices to Home Assistant."
kontrola_zdroju: "2026-12-18"
translationKey: "matter.index"
---

## Matter is a common control standard

Matter is an application standard for the smart home. It defines common device types and commands but is not a radio network of its own. A Matter device can communicate over **Wi‑Fi, Ethernet or Thread**. When buying, check the network as well as the Matter logo.

Home Assistant uses the Matter integration and a separate Matter Server that acts as a controller. Devices are added to its “fabric”. Communication is local, although a manufacturer can require its own app or account for initial setup, firmware updates or access to a pairing code.

## Matter over Wi‑Fi and Matter over Thread

A **Matter-over-Wi‑Fi** device uses the home wireless network and does not require a Thread border router for itself. Many products use the 2.4 GHz band; check the exact product instructions.

A **Matter-over-Thread** device needs an available Thread network and border router that connects it to the home network. During commissioning, the phone and Home Assistant need access to the correct Thread credentials. Thread carries the data, while Matter defines how the device is controlled.

## What multi-admin means

Multi-admin allows a supported Matter device to be shared among multiple controllers. A device already used in an Apple or Google home can be shared into Home Assistant's own fabric using the supported procedure. This normally involves a new pairing code created by the existing platform, not the original QR code.

Matter support does not guarantee every vendor-specific feature. A native integration can offer more entities and settings. Compare the functions you need and the device types currently supported by Home Assistant before changing how a product is connected.

## Where to start and what to check

Add the Matter integration under **Settings → Devices & services**. On Home Assistant OS, the flow can install the official Matter Server app. Use an up-to-date Companion app on the phone and choose the correct process for a new device or one shared from another platform.

If commissioning fails, check the network type, IPv6 and mDNS availability, phone distance and, for Thread devices, the border router. Complex VLANs, client isolation and multicast filtering can interrupt discovery.

## Sources

- [Home Assistant: Matter](https://www.home-assistant.io/integrations/matter/)
- [Connectivity Standards Alliance: Matter](https://csa-iot.org/all-solutions/matter/)
