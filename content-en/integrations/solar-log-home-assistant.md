---
title: "Solar-Log in Home Assistant: local PV monitoring"
seoTitle: "Solar-Log and Home Assistant: production and consumption via JSON"
integrationName: "Solar-Log"
description: "Connect a Solar-Log monitor through its local JSON interface and track production and consumption without cloud access."
cas: "12 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/solar-log-home-assistant.png"
obrazek_alt: "A Solar-Log PV monitor providing local production and consumption data to Home Assistant"
temata: ["Solar-Log", "Solar", "JSON", "Consumption", "Local network"]
related: ["integrations/solaredge-home-assistant", "integrations/solax-power-home-assistant", "integrations/solaredge-modbus-home-assistant"]
translationKey: "integrations.solar-log-home-assistant"
---

**Solar-Log** reads the local open JSON interface of Solar-Log monitoring devices. Home Assistant documents support for firmware 3.x. Sensors include aggregate AC and DC power, voltage, daily through lifetime production, and consumption when it is measured. Some values, such as efficiency and available power, are calculated by the client library.

Configure a normal user password under **Configuration → System → Access control**. An unprotected JSON interface exposes only limited data and is not recommended. Add **Solar-Log** in Home Assistant with a name, IP address or URL, confirm that a user password is available, and enter it. A reserved IP address is more dependable than the default `http://solar-log` hostname.

Useful scenarios start a flexible load after available power remains above a threshold, or notify you when the last-update value stops changing.

```yaml
alias: Solar-Log – updates stopped
triggers:
  - trigger: state
    entity_id: sensor.solar_log_last_update
    for: "00:30:00"
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Solar-Log"
      message: "The monitor has not provided a new update for 30 minutes."
mode: single
```

Replace the entity ID. Use cumulative kWh sensors, not W power sensors, in the Energy dashboard. If connection fails, check firmware, password and JSON access from the same local network. Missing extra sensors often mean that setup did not include the user password. Never expose the monitor directly to the internet.

## Sources

- [Home Assistant: Solar-Log integration](https://www.home-assistant.io/integrations/solarlog/)
- [Solar-Log product documentation](https://www.solar-log.com/en/support/downloads/)

