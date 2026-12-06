---
title: "Victron BLE in Home Assistant: battery data over Bluetooth"
seoTitle: "Victron BLE and Home Assistant: encrypted Instant Readout"
integrationName: "Victron BLE"
description: "Add supported Victron devices through encrypted Bluetooth Instant Readout without a cloud account."
cas: "11 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/victron-ble-home-assistant.png"
obrazek_alt: "A Victron battery monitor and solar charger broadcasting encrypted Bluetooth data to Home Assistant"
temata: ["Victron BLE", "Bluetooth", "Instant Readout", "Battery", "Solar charger"]
related: ["integrations/victron-gx-home-assistant", "integrations/victron-remote-monitoring-home-assistant", "integrations/bluetooth-home-assistant"]
translationKey: "integrations.victron-ble-home-assistant"
---

**Victron BLE** passively receives encrypted Instant Readout advertisements, with no cloud account or permanent connection. Supported categories include SmartShunt and BMV monitors, SmartSolar and BlueSolar MPPT chargers, Blue Smart chargers, Orion products and selected VE.Bus, Lynx and smart battery devices. An unsupported Victron device may expose only signal strength.

Set up Home Assistant Bluetooth and ensure reception near the equipment; use a Bluetooth proxy for a remote plant room. In VictronConnect open the device, go to **Settings → Product Info**, enable **Instant Readout via Bluetooth**, select **Show**, and copy its per-device encryption key. Configure the discovered device in Home Assistant with that key and protect it like a password.

Useful automations warn about low battery charge or missing solar-charger updates during expected daylight:

```yaml
alias: Victron BLE – low battery
triggers:
  - trigger: numeric_state
    entity_id: sensor.smartshunt_state_of_charge
    below: 30
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Victron"
      message: "Battery charge has fallen below 30%."
mode: single
```

Replace the entities in the automation YAML editor. Signal strength only usually means an unsupported model or wrong key. If discovery fails, close an active VictronConnect session, check Instant Readout, range and the Bluetooth proxy. Updates arrive whenever the device broadcasts; this integration monitors rather than controls equipment.

## Sources

- [Home Assistant: Victron BLE integration](https://www.home-assistant.io/integrations/victron_ble/)
- [Victron Energy: Instant Readout encryption data](https://www.victronenergy.com/media/pg/Blue_Smart_IP67_Charger_230V_manual/en/monitoring---bsc---psc.html)

