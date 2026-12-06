---
title: "SolarEdge in Home Assistant: cloud data and module statistics"
seoTitle: "SolarEdge and Home Assistant: cloud solar monitoring"
integrationName: "SolarEdge"
description: "Connect the SolarEdge Monitoring API, monitor site and battery data, and compare production statistics for individual modules."
cas: "13 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/solaredge-home-assistant.png"
obrazek_alt: "A solar installation sending cloud statistics to Home Assistant"
temata: ["SolarEdge", "Solar", "Monitoring API", "Battery", "Module statistics"]
related: ["integrations/solaredge-modbus-home-assistant", "integrations/solax-power-home-assistant", "integrations/solar-log-home-assistant"]
translationKey: "integrations.solaredge-home-assistant"
---

The **SolarEdge** integration uses the cloud Monitoring Portal. It can create whole-site sensors from a site ID and API key, and it can import per-inverter, string and module production into long-term statistics using portal credentials. Use the separate SolarEdge Modbus integration when you need fast local readings.

In the Monitoring Portal, open **Admin → Site Access → Access Control → API Access**, generate a key and note the site ID. Ask the installer or site administrator if the Admin menu is unavailable. Module statistics additionally require an account that can access the Layout tab.

Add **SolarEdge** under **Settings → Devices & services**. Enable site sensors, module statistics, or both. Site data includes current power, energy today and lifetime energy; supported batteries add charge, power and daily charge or discharge. Home Assistant polls site data every 15 minutes to stay within the 300-request daily limit. Module production for the last seven days is imported every 12 hours as statistics rather than normal real-time entities.

## Energy use and module comparison

Select the cumulative kWh production sensor for the Energy dashboard. Cloud latency makes this integration unsuitable for second-by-second load control. It is useful for an evening low-production alert and for comparing modules on the same roof face over weeks.

Add this card through the dashboard YAML editor and replace the statistic IDs selected under **Settings → Tools → Statistics**:

```yaml
type: statistics-graph
title: Daily module production
chart_type: line
period: day
days_to_show: 30
stat_types:
  - change
entities:
  - solaredge:REPLACE_MODULE_ID_1
  - solaredge:REPLACE_MODULE_ID_2
```

Treat the API key and especially the portal password as secrets. Cloud data stops during internet or SolarEdge service outages. Authentication errors usually indicate a wrong key, site ID or missing permissions; empty module data should be checked against the Layout tab. SolarEdge cloud and SolarEdge Modbus can be used together without serving the same purpose.

## Sources

- [Home Assistant: SolarEdge integration](https://www.home-assistant.io/integrations/solaredge/)
- [SolarEdge Monitoring Server API](https://knowledge-center.solaredge.com/sites/kc/files/se_monitoring_api.pdf)

