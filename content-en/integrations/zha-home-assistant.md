---
title: "ZHA in Home Assistant: coordinator, mesh, and Zigbee pairing"
seoTitle: "ZHA and Home Assistant: setup, pairing, and Zigbee mesh"
integrationName: "ZHA"
description: "A practical ZHA guide covering coordinators, setup, Zigbee pairing, channels, mesh planning, backups, and automations."
cas: "18 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/zha-home-assistant.png"
obrazek_alt: "A Zigbee coordinator connected to lights, a plug, and sensors in a home mesh network"
temata: ["ZHA", "Zigbee", "Mesh", "Coordinator", "Automation"]
related: ["zigbee/zha-vs-zigbee2mqtt", "buying-guide/home-assistant-connect-zbt-2", "help/device-not-responding"]
translationKey: "integrations.zha-home-assistant"
---

**Zigbee Home Automation (ZHA)** connects Zigbee products directly to Home Assistant. One coordinator, such as Home Assistant Connect ZBT-2, creates a local network for lights, plugs, buttons, locks, and sensors. ZHA is built in and does not require MQTT or a separate application.

## Coordinator, routers, and channel planning

The coordinator creates the network and stores essential network data. Permanently powered devices usually act as routers; battery devices usually do not. Use a USB extension cable to move the radio away from USB 3 equipment and metal. Add powered routers before placing distant battery sensors.

Zigbee shares 2.4 GHz with Wi-Fi. Do not change the Zigbee channel without a reason: devices may need time or manual help to rediscover the network. Plan Wi-Fi and Zigbee channels before building a large installation.

## Installation and pairing

1. Connect the coordinator and restart Home Assistant.
2. Open **Settings → Devices & services** and configure the discovered adapter, or add **Zigbee Home Automation**.
3. Select the serial device. For manual setup, prefer a stable `/dev/serial/by-id/` path.
4. Let ZHA detect the radio and create the network.
5. Create a ZHA network backup.
6. Select **Add device**, then reset the new device according to its manual.

Pair close to the coordinator first. A device previously used with another hub normally needs a factory reset. Supported entities depend on the exact model and its Zigbee implementation.

## Example 1: motion-controlled light

```yaml
alias: ZHA - hallway light on motion
triggers:
  - trigger: state
    entity_id: binary_sensor.hallway_motion
    from: "off"
    to: "on"
conditions:
  - condition: sun
    after: sunset
    before: sunrise
actions:
  - action: light.turn_on
    target:
      entity_id: light.hallway
  - delay: "00:02:00"
  - action: light.turn_off
    target:
      entity_id: light.hallway
mode: restart
```

## Example 2: low battery warning

```yaml
alias: ZHA - low door sensor battery
triggers:
  - trigger: numeric_state
    entity_id: sensor.front_door_battery
    below: 20
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Low Zigbee battery"
      message: "The front-door sensor battery is below 20%."
mode: single
```

Replace every example entity ID with the IDs from your installation.

## Backups and troubleshooting

Use ZHA's supported migration flow when replacing a coordinator. A Home Assistant backup and a radio network backup protect different parts of the installation.

- Reset and pair a missing device close to the coordinator.
- Add powered routers for poor coverage and allow the mesh time to reorganize.
- If ZHA fails to start, check the serial path and make sure no other application owns the port.
- Missing features may require a newer Home Assistant release or device-specific support.
- OTA firmware availability depends on the manufacturer and can be slow for sleeping devices.

ZHA is the simplest tightly integrated route for local Zigbee. Zigbee2MQTT offers a different compatibility list and advanced controls but adds MQTT and another service.

## Sources

- [Home Assistant: Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Zigbee overview](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant Connect ZBT-2](https://www.home-assistant.io/connect/zbt-2/)
- [zigpy project](https://github.com/zigpy/zigpy)
