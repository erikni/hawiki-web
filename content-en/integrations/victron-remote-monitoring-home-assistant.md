---
title: "Victron Remote Monitoring in Home Assistant: energy forecasts"
seoTitle: "Victron VRM and Home Assistant: solar and consumption forecasts"
integrationName: "Victron Remote Monitoring"
description: "Connect VRM with an access token and add solar production and consumption forecasts to Home Assistant."
cas: "11 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/victron-remote-monitoring-home-assistant.png"
obrazek_alt: "The Victron cloud creating solar production and consumption forecasts for Home Assistant"
temata: ["Victron VRM", "Forecast", "Solar", "Consumption", "Energy dashboard"]
related: ["integrations/victron-gx-home-assistant", "integrations/victron-ble-home-assistant", "integrations/solax-power-home-assistant"]
translationKey: "integrations.victron-remote-monitoring-home-assistant"
---

**Victron Remote Monitoring (VRM)** imports cloud statistics and forecasts for production and consumption, including current and next hour, today, tomorrow and a multi-day outlook. It is not a live local control integration; use Victron GX for that.

Forecasts require a solar installation with complete consumption measurement and at least 30 days of VRM history. Create a token under **Preferences → Integrations → Access tokens** in VRM. The token grants broad portal access, including control, so store it like a password.

Add **Victron Remote Monitoring** in Home Assistant, paste the token and select a site. Data refreshes every 60 minutes. Configure actual solar production in the Energy dashboard first, then select VRM as its production forecast.

Useful scenarios schedule a flexible load around the predicted production peak, while still checking real export power, or warn in the evening about a low forecast for tomorrow.

```yaml
alias: VRM – low production tomorrow
triggers:
  - trigger: time
    at: "19:00:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.vrm_estimated_energy_production_tomorrow
    below: 5
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Solar forecast"
      message: "VRM expects less than 5 kWh of production tomorrow."
mode: single
```

Replace the entity and threshold. Invalid authentication calls for a new token; no sites usually means missing account permission. Forecasts may remain unavailable during the first 30 days or with incomplete consumption measurement. Revoke a suspected leaked token immediately.

## Sources

- [Home Assistant: Victron Remote Monitoring](https://www.home-assistant.io/integrations/victron_remote_monitoring/)
- [Victron Energy VRM API](https://vrm-api-docs.victronenergy.com/)

