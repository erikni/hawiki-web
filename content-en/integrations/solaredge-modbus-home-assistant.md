---
title: "SolarEdge Modbus in Home Assistant: fast local solar data"
seoTitle: "SolarEdge Modbus and Home Assistant: local solar without cloud"
integrationName: "SolarEdge Modbus"
description: "Connect a SolarEdge inverter through Modbus TCP for fast production, meter and battery data and carefully controlled actions."
cas: "17 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/solaredge-modbus-home-assistant.png"
obrazek_alt: "A SolarEdge inverter providing local panel, battery and grid data to Home Assistant over Modbus TCP"
temata: ["SolarEdge Modbus", "Modbus TCP", "Solar", "Battery", "Local network"]
related: ["integrations/solaredge-home-assistant", "integrations/solax-power-home-assistant", "integrations/solar-log-home-assistant"]
translationKey: "integrations.solaredge-modbus-home-assistant"
---

**SolarEdge Modbus** reads an inverter directly over local Modbus TCP, without an account, API key or cloud service. Values arrive every few seconds, making it suitable for the Energy dashboard and surplus-power automations. Keep the SolarEdge cloud integration as well if you need layout and per-module statistics.

Networked single- and three-phase SolarEdge inverters with Modbus TCP are supported; a connected meter adds import and export, while a battery adds charge and energy flow. Standalone SolarEdge EV chargers are not supported.

For a displayless inverter, briefly move its switch to P, join the service Wi‑Fi, open `http://172.16.0.1`, and enable Modbus TCP under **Site Communication**. Older display models use their local menu. Ports commonly use 1502 or 502 depending on configuration. Reserve the inverter IP address, then add **SolarEdge Modbus** in Home Assistant with host, port and Modbus address.

Use cumulative production, meter import/export and battery charge/discharge energy in the Energy dashboard. Verify sign conventions before automating a load:

```yaml
alias: SolarEdge Modbus – solar surplus load
triggers:
  - trigger: numeric_state
    entity_id: sensor.solaredge_meter_power
    below: -1800
    for: "00:05:00"
conditions:
  - condition: state
    entity_id: input_boolean.appliance_ready
    state: "on"
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.appliance
mode: single
```

Replace all entities; this example assumes negative meter power means export. Another useful automation reports inverter faults.

Some systems expose controls for power, storage or export. Changing them can affect electrical safety and grid compliance, so use them only with installer guidance and a record of original values. Modbus TCP is not inherently encrypted or strongly authenticated: never expose it to the internet and permit access only from Home Assistant. Missing updates often indicate a second Modbus client, changed IP, disabled service or wrong port.

## Sources

- [Home Assistant: SolarEdge Modbus integration](https://www.home-assistant.io/integrations/solaredge_modbus/)
- [SolarEdge SunSpec Modbus technical note](https://knowledge-center.solaredge.com/sites/kc/files/sunspec-implementation-technical-note.pdf)

