---
title: "Matter in Home Assistant: server, Thread, and commissioning"
seoTitle: "Matter and Home Assistant: setup, Thread, and multi-admin"
integrationName: "Matter"
description: "Set up Matter Server, commission Wi-Fi or Thread devices, share them with multi-admin, automate entities, and troubleshoot."
cas: "18 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/matter-home-assistant.png"
obrazek_alt: "Matter devices over Wi-Fi and Thread connected to a local Home Assistant controller"
temata: ["Matter", "Thread", "Wi-Fi", "Multi-admin", "Local network", "Automation"]
related: ["buying-guide/zigbee-wifi-thread-matter", "buying-guide/home-assistant-connect-zbt-2", "help/device-not-responding"]
translationKey: "integrations.matter-home-assistant"
---

The **Matter** integration controls compatible devices over the local IP network. A product can use Wi-Fi, Ethernet, or Thread; Matter is the application standard above those transports, not another radio technology.

Home Assistant uses a separate Matter Server to manage its fabric. The supported and recommended setup is Home Assistant OS with the official Matter Server app. A Container installation requires a separately managed Matter Server.

## Requirements and setup

You need an up-to-date Home Assistant, the Companion app, the device QR or numeric setup code, working IPv6 and multicast, and Bluetooth on the commissioning phone. A Matter-over-Thread device also needs a Thread border router and the correct Thread credentials.

1. Add **Matter** under **Settings → Devices & services**.
2. On Home Assistant OS, approve installation of the Matter Server app.
3. In the Companion app, choose **Add Matter device** and scan the code.
4. Verify the created entities after commissioning.

Keep the setup code. A factory reset requires it again. A Thread border router forwards encrypted IP traffic; it is not itself the Matter controller.

## Multi-admin

If the device already belongs to Apple Home, Google Home, or another fabric, create a new sharing code in that platform and add it to Home Assistant as an existing device. This is different from commissioning a factory-new device. Each controller keeps its own fabric and automations.

## Example 1: turn off a Matter light when leaving

```yaml
alias: Matter - turn off office light when leaving
triggers:
  - trigger: state
    entity_id: person.jane
    from: "home"
    to: "not_home"
conditions: []
actions:
  - action: light.turn_off
    target:
      entity_id: light.matter_office
mode: single
```

## Example 2: door left open

```yaml
alias: Matter - patio door open for five minutes
triggers:
  - trigger: state
    entity_id: binary_sensor.matter_patio
    from: "off"
    to: "on"
    for: "00:05:00"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Open door"
      message: "The patio door has been open for five minutes."
mode: single
```

## Troubleshooting

- Update Home Assistant, Companion app, Matter Server, and device firmware.
- Ensure the phone uses the correct home network during commissioning.
- A Thread device needs a working border router and shared Thread credentials.
- Do not block IPv6, mDNS, or multicast between required local segments.
- Share an already commissioned device through multi-admin instead of treating it as new.
- Download diagnostics before a factory reset.

Matter provides local, cross-vendor control, but does not guarantee that vendor-only features are represented by standard Matter clusters.

## Sources

- [Home Assistant: Matter integration](https://www.home-assistant.io/integrations/matter/)
- [Home Assistant: Matter explained](https://www.home-assistant.io/connectivity/matter/)
- [Home Assistant: Thread](https://www.home-assistant.io/integrations/thread/)
- [Connectivity Standards Alliance: Matter](https://csa-iot.org/all-solutions/matter/)
