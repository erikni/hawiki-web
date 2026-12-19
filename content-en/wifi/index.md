---
type: hub
title: "Wi‑Fi in Home Assistant"
seoTitle: "Wi‑Fi in Home Assistant: devices, networks and local control"
description: "Understand the role of Wi‑Fi in Home Assistant, the difference between a home network and the internet, and what to check on smart devices."
kontrola_zdroju: "2026-12-18"
translationKey: "wifi.index"
---

## Wi‑Fi is a connection, not a control method

Wi‑Fi connects Home Assistant, phones and smart devices to the home network. The Wi‑Fi logo alone does not tell you whether a device communicates locally or through the manufacturer's cloud. That depends on the device integration and firmware. Two products on the same router can therefore behave differently during an internet outage.

Home Assistant itself can use Ethernet or Wi‑Fi. A cable is usually preferable for a permanently installed server when available, because the connection does not depend on radio reception at that location. Wi‑Fi remains useful for devices without a wired interface.

## 2.4 GHz and 5 GHz

Many smart plugs, lights and sensors support only 2.4 GHz. Pairing requirements differ by manufacturer, so check the supported band, network name, password and setup instructions when adding a device fails. Do not begin troubleshooting by disabling router security features.

Wi‑Fi, Zigbee and Thread can use nearby radio spectrum. This does not automatically create a problem, but checking access-point placement, radio adapters and busy channels can help when connections become unreliable.

## A home network is not the internet

When internet access fails, the router and home Wi‑Fi can continue working. Local integrations may therefore keep communicating, while cloud services become unavailable. Turning off the router, however, also interrupts local communication between Home Assistant and Wi‑Fi devices.

Before buying a device, check the integration documentation for its connection class and supported functions. “Local” does not guarantee that the product never needs an account, app or internet access for initial setup or firmware updates.

## A practical start and diagnostics

Open **Settings → System → Network** and check the interface used by Home Assistant. For a device, verify in the router that it received an address and is reachable on the home network. First distinguish among three conditions: the internet is down, Wi‑Fi is down, or only one device is unavailable.

Networks with VLANs require correct routing and discovery traffic for the relevant integration. For a beginner adding a device for the first time, a normal home network without client isolation is the simplest starting point.

## Sources

- [Home Assistant: network configuration](https://www.home-assistant.io/docs/configuration/network/)
- [Home Assistant: integration communication classes](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
