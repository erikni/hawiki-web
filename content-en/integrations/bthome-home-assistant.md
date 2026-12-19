---
title: "BTHome in Home Assistant: sensors, encryption, and Shelly BLU"
seoTitle: "BTHome and Home Assistant: BLE sensors and encryption"
integrationName: "BTHome"
description: "A practical guide to BTHome in Home Assistant: BLE advertisements, bindkeys, Shelly BLU sensors, Bluetooth proxies, and automations."
cas: "16 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/bthome-home-assistant.png"
obrazek_alt: "BTHome sensors sending encrypted Bluetooth messages through a local proxy to a smart home"
temata: ["BTHome", "Bluetooth", "Bluetooth Low Energy", "Shelly BLU", "Encryption", "Automation"]
related: ["integrations/bluetooth-home-assistant", "getting-started/devices-entities-and-integrations", "help/device-not-responding"]
translationKey: "integrations.bthome-home-assistant"
---

The **BTHome** integration turns efficient Bluetooth Low Energy advertisements into Home Assistant devices and entities. A sensor can broadcast temperature, humidity, a contact state, motion, battery level, or a button event without maintaining a connection. BTHome is an open format, not a single-vendor brand; it is used by DIY hardware and products such as selected Shelly BLU sensors.

## BTHome and Bluetooth have different jobs

The Bluetooth integration manages local adapters and remote proxies. It receives an advertisement and passes it to the correct parser. BTHome then recognizes the payload, decrypts it when required, and creates entities. Both layers must work.

BTHome v2 uses service UUID `0xFCD2`. One advertisement can contain several measured objects and trigger-based events. Version 1 is obsolete; prefer v2 for new firmware. Reception is local push, but BLE broadcasts are not guaranteed delivery.

## Requirements and setup

- a working Home Assistant Bluetooth adapter or supported proxy,
- a device broadcasting BTHome v1 or v2,
- the 32-character hexadecimal bindkey for an encrypted device,
- adequate radio coverage and a healthy sensor battery.

Open **Settings → Connectivity → Bluetooth → Adapters** and verify reception. Put the sensor into its advertising or pairing mode, then check **Settings → Devices & services → Discovered**. Select the BTHome device and enter its bindkey if requested. You can also add BTHome manually, but the device appears only after Home Assistant receives a valid advertisement. YAML configuration is not needed.

Entity IDs vary by model. Names such as `sensor.basement_temperature` and `binary_sensor.window_contact` are examples only.

## Encryption and Shelly BLU

BTHome v2 can encrypt advertisement data with AES-CCM and a shared 16-byte key. Store the bindkey like a password; never publish it in an issue, screenshot, or repository. Encryption prevents casual reading, but it is not sufficient authentication for unlocking a door, disabling an alarm, or another critical action.

Selected Shelly BLU products broadcast BTHome v2. A local adapter or suitable proxy can receive them without the Shelly cloud or MQTT. A Shelly gateway is not automatically a Home Assistant Bluetooth proxy. Verify the actual data path and obtain an encrypted device's key using the model-specific Shelly instructions.

## Example 1: window open for ten minutes

Paste the complete block into one automation's YAML editor and replace the entity ID.

```yaml
alias: BTHome - window open for ten minutes
triggers:
  - trigger: state
    entity_id: binary_sensor.bedroom_window
    from: "off"
    to: "on"
    for: "00:10:00"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Open window"
      message: "The bedroom window has been open for ten minutes."
mode: single
```

## Example 2: sustained high humidity

```yaml
alias: BTHome - high bathroom humidity
triggers:
  - trigger: numeric_state
    entity_id: sensor.bathroom_humidity
    above: 75
    for: "00:05:00"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "High humidity"
      message: "Bathroom humidity is {{ states('sensor.bathroom_humidity') }} %."
mode: single
```

## Troubleshooting and limits

- If nothing is discovered, verify Bluetooth reception, range, battery, and the advertised format.
- A bindkey prompt means the payload is encrypted; enter the key, not the MAC address or account password.
- Delayed values may be normal for a battery device with a long advertising interval.
- Intermittent buttons benefit from a closer proxy and less metal shielding.
- Duplicate actions can result from repeated packets or parallel automations.

BTHome is a strong local choice for measurements and ordinary buttons. Use a protocol designed for acknowledged delivery and strong authentication for safety-critical commands.

## Sources

- [Home Assistant: BTHome integration](https://www.home-assistant.io/integrations/bthome/)
- [BTHome open standard](https://bthome.io/)
- [BTHome v2 advertisement format](https://bthome.io/format/)
- [BTHome encryption and limitations](https://bthome.io/encryption/)
- [Shelly BLU documentation](https://www.shelly.com/blogs/documentation/shelly-blu-assistant-web-interface-guide)
- [Home Assistant: Bluetooth integration](https://www.home-assistant.io/integrations/bluetooth/)
