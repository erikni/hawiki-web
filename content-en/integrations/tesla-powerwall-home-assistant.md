---
title: "Tesla Powerwall in Home Assistant: local energy and backup status"
seoTitle: "Tesla Powerwall and Home Assistant: battery and Energy dashboard"
integrationName: "Tesla Powerwall"
description: "Connect Powerwall locally, monitor battery, home, grid and solar flow, and handle off-grid status safely."
cas: "13 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/tesla-powerwall-home-assistant.png"
obrazek_alt: "A Powerwall home battery, solar panels and grid flow displayed in Home Assistant"
temata: ["Tesla Powerwall", "Battery", "Backup power", "Energy dashboard", "Local network", "Wi-Fi"]
related: ["integrations/tesla-fleet-home-assistant", "integrations/solaredge-home-assistant", "integrations/victron-gx-home-assistant"]
translationKey: "integrations.tesla-powerwall-home-assistant"
---

The **Tesla Powerwall** integration talks to a local Backup Gateway or Powerwall. Powerwall 2 is supported; Powerwall 3 works with documented limitations, while Powerwall 1 is unsupported. You need the local IP address and the last five characters of the gateway password, or the last five characters of its serial number when no separate password exists.

Add the discovered device under **Settings → Devices & services**, or add Tesla Powerwall manually. Reserve its IP address in the router. Powerwall 2 exposes aggregate battery, home, grid and solar power, charge, backup reserve, electrical measurements and lifetime energy flows. Its Off‑Grid switch simulates an outage and must only be used with a safely commissioned system and Tesla guidance.

Powerwall 3 has a more restricted local API: off-grid operation, backup reserve and per-battery entities are unavailable, while aggregate power flow, charge and lifetime energy remain.

Use cumulative kWh import and export sensors in the Energy dashboard. Battery power is documented as negative while charging, so verify the direction. Useful automations notify the household when the grid is down and charge is low, or postpone a flexible load during heavy battery discharge.

```yaml
alias: Powerwall – low battery during outage
triggers:
  - trigger: numeric_state
    entity_id: sensor.powerwall_charge
    below: 25
conditions:
  - condition: state
    entity_id: binary_sensor.powerwall_grid_status
    state: "off"
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Powerwall"
      message: "The grid is down and battery charge is below 25%."
mode: single
```

Replace the entities and notification service in the automation YAML editor. Never expose the gateway to the internet. If setup fails, verify network reachability, the correct five-character credential and the current Powerwall 3 limitations.

## Sources

- [Home Assistant: Tesla Powerwall integration](https://www.home-assistant.io/integrations/powerwall/)
- [Tesla Powerwall owner documents](https://www.tesla.com/support/energy/powerwall/documents/documents)
- [Tesla: connecting Powerwall to Wi‑Fi](https://www.tesla.com/support/energy/powerwall/mobile-app/connecting-powerwall-wi-fi)

