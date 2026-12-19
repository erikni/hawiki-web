---
type: hub
title: "Bluetooth in Home Assistant"
seoTitle: "Bluetooth in Home Assistant: BLE, proxies and BTHome"
description: "Learn how Home Assistant receives Bluetooth Low Energy devices, when to use a local adapter or proxy, and how to improve range."
kontrola_zdroju: "2026-12-18"
translationKey: "bluetooth.index"
---

## What Bluetooth means in Home Assistant

Home Assistant supports **Bluetooth Low Energy (BLE)** devices such as thermometers, sensors, locks and buttons. The integration does not support Bluetooth Classic or Bluetooth audio devices such as ordinary speakers and headphones. Receiving a signal does not necessarily create entities: Home Assistant also needs an integration for the device or its broadcast format, such as BTHome.

Bluetooth has a shorter range than typical home Wi‑Fi. Walls, metal cabinets and the position of the Home Assistant computer can therefore determine whether a sensor remains reliably available.

## Adapter or Bluetooth proxy

A local adapter is a radio connected directly to the system running Home Assistant. It is a simple choice for a small area. A short USB extension cable can move a USB adapter away from the computer and other sources of interference.

A **Bluetooth proxy** receives signals elsewhere in the home and forwards them to Home Assistant over Ethernet or Wi‑Fi. It can extend coverage into other rooms. Some proxies only receive advertisements, while others can also make active connections. Check the requirements of the device integration before buying a proxy.

## BLE, BTHome and a proxy are different things

- **BLE** is the low-energy form of Bluetooth used by many battery devices.
- **BTHome** is a format for broadcasting measurements over BLE and can use encryption.
- A **Bluetooth proxy** is a path that carries the signal to Home Assistant.
- A **device integration** turns the received data into devices and entities.

## Where to start

Open **Settings → Connectivity → Bluetooth** and check the available adapters and proxies. Then open **Settings → Devices & services** to review discovered devices. If a sensor does not appear, check its battery, range, supported integration and whether it requires an active connection.

Troubleshoot range gradually: first move the sensor or adapter, then try a proxy closer to the device. Do not add several proxies before confirming that radio coverage is the actual problem.

## Sources

- [Home Assistant: Bluetooth](https://www.home-assistant.io/connectivity/bluetooth/)
- [Bluetooth SIG: Bluetooth Low Energy](https://www.bluetooth.com/bluetooth-resources/the-bluetooth-low-energy-primer/)
