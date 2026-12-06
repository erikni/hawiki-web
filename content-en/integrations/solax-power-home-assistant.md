---
title: "SolaX Power in Home Assistant: local inverter data"
seoTitle: "SolaX Power and Home Assistant: solar and battery data"
integrationName: "SolaX Power"
description: "Connect a SolaX inverter over the local network, monitor solar, battery and grid flow, and configure the Energy dashboard."
cas: "12 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/solax-power-home-assistant.png"
obrazek_alt: "Solar panels, a home battery and inverter connected locally to Home Assistant"
temata: ["SolaX Power", "Solar", "Battery", "Energy dashboard", "Local network"]
related: ["integrations/solaredge-home-assistant", "integrations/solaredge-modbus-home-assistant", "integrations/tesla-powerwall-home-assistant"]
translationKey: "integrations.solax-power-home-assistant"
---

The **SolaX Power** integration reads a supported inverter through its local REST API. It does not require SolaXCloud or an internet connection. Depending on the inverter, meter and battery, Home Assistant can expose PV production, battery charge and power, home load, and grid import or export.

Give the inverter or Wi‑Fi adapter a reserved IP address and keep it on the same reachable network as Home Assistant. The integration normally detects the model; if several models match, select the exact one shown on the product label. The integration is mainly for monitoring, not a universal tool for changing protected inverter settings.

## Setup and Energy dashboard

Go to **Settings → Devices & services → Add integration → SolaX Power**, enter the local IP address, and complete model selection if requested. Review the entities before building automations because names, availability and sign conventions vary by model and firmware.

For the Energy dashboard, select cumulative energy sensors in kWh: grid consumption, return to grid and solar production. Add battery charge and discharge energy when available. If battery power is positive while charging and negative while discharging, choose the inverted power direction in the dashboard settings.

To combine two PV inputs, add this to `configuration.yaml` and replace the entity IDs:

```yaml
template:
  - sensor:
      - name: "SolaX total PV power"
        unique_id: solax_total_pv_power
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: >-
          {{ states('sensor.solax_pv1_power') | float(0)
             + states('sensor.solax_pv2_power') | float(0) }}
```

Check the configuration and restart Home Assistant after saving.

## Practical uses and troubleshooting

Use sustained export power to start a flexible load such as water heating, with a delay and a safety margin. A second useful automation warns when production stays at zero during daylight; combine it with sun position or a forecast to avoid night-time alerts.

If setup fails, verify the IP address, local Wi‑Fi signal and firmware. Missing consumption or export data often means that no compatible meter is installed or that the inverter does not expose it through the local API. Wrong signs or implausible values usually point to a model mismatch.

Local polling keeps operational data inside the home, but the inverter API may have limited authentication. Do not expose it to the internet, restrict access to the trusted Home Assistant network, and leave grid-protection parameters to a qualified installer.

## Sources

- [Home Assistant: SolaX Power integration](https://www.home-assistant.io/integrations/solax/)
- [SolaX Power: SolaXCloud and local mode](https://kb.solaxpower.com/solution/detail/2c9fa414901535f80190bfb230b21c6e)

