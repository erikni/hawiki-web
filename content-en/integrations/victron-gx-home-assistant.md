---
title: "Victron GX in Home Assistant: local MQTT monitoring and control"
seoTitle: "Victron GX and Home Assistant: secure Venus OS MQTT"
integrationName: "Victron GX"
description: "Connect Cerbo GX and other Venus OS devices over local MQTT, monitor the energy system, and manage recorder growth."
cas: "15 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/victron-gx-home-assistant.png"
obrazek_alt: "A Victron GX device linking an inverter, battery, solar charger and EV charger to Home Assistant over MQTT"
temata: ["Victron GX", "MQTT", "Venus OS", "Battery", "Energy dashboard"]
related: ["integrations/victron-ble-home-assistant", "integrations/victron-remote-monitoring-home-assistant", "integrations/mqtt-home-assistant"]
translationKey: "integrations.victron-gx-home-assistant"
---

**Victron GX** connects directly to the local MQTT broker on a Venus OS device. It supports Cerbo GX, Venus GX and Color Control GX plus connected MultiPlus or Quattro inverters, solar chargers, battery monitors, meters and EV chargers. Monitoring and supported controls continue without the VRM cloud.

Update Venus OS, enable **Settings → Integrations → MQTT Access**, and review the **Local Network Security Profile**. Home Assistant tries TLS on port 8883 before unencrypted port 1883; prefer the Secured profile and TLS. For token pairing, enable **MQTT Devices → Pairing mode** on the GX device and submit in Home Assistant within 120 seconds. Older setups use the local IP, port and configured password.

Entities update when MQTT values arrive. Depending on the system, they cover battery, AC and DC power, grid, solar, loads, chargers, alarms and operating modes. Begin with monitoring and notifications before enabling controls.

```yaml
alias: Victron GX – low battery
triggers:
  - trigger: numeric_state
    entity_id: sensor.victron_system_battery_state_of_charge
    below: 25
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Victron GX"
      message: "Battery state of charge has fallen below 25%."
mode: single
```

Replace the entity ID. Use suitable cumulative sensors in the Energy dashboard. GX systems may create many high-churn entities, so disable unused ones or exclude selected diagnostics from Recorder.

If connection fails, verify MQTT Access, network reachability, firewall ports and security profile. Repeat token pairing inside a fresh window or reauthenticate after a password change. Never expose MQTT or the remote console directly to the internet.

## Sources

- [Home Assistant: Victron GX integration](https://www.home-assistant.io/integrations/victron_gx/)
- [Victron Energy: Venus GX MQTT configuration](https://www.victronenergy.com/media/pg/Venus_GX/en/configuration.html)
- [Victron Energy: Venus OS 3.50 security](https://www.victronenergy.com/blog/2024/10/30/venus-os-v3-50-new-user-interface-security-and-generator-improvements)

