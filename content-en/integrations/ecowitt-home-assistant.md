---
title: "Ecowitt in Home Assistant: local weather, rain, and pool data"
seoTitle: "Ecowitt and Home Assistant: local weather-station data"
integrationName: "Ecowitt"
description: "Configure Ecowitt local callbacks, supported gateways, weather sensors, pool temperature, automations, and troubleshooting."
cas: "16 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/ecowitt-home-assistant.png"
obrazek_alt: "A garden weather station, soil sensor, and pool thermometer sending local data to Home Assistant"
temata: ["Ecowitt", "Weather station", "Local data", "Rain", "Pool"]
related: ["help/internet-outage", "guides/home-dashboard", "help/automation-not-working"]
translationKey: "integrations.ecowitt-home-assistant"
---

The **Ecowitt** integration receives measurements from a compatible gateway over the local network. The gateway periodically posts data to a callback endpoint in Home Assistant, so normal operation does not require the Ecowitt cloud.

Current Home Assistant documentation lists GW1200, GW2000, and GW3000 gateways. The older GW1100 is not on the current reported-supported list. Existing owners should verify that their firmware provides **Customized/DIY Upload** instead of treating it as a guaranteed new purchase.

## Setup

The gateway and Home Assistant must reach each other. Ecowitt sends HTTP callbacks and does not support HTTPS for this endpoint. Use the private LAN address shown by the integration; do not expose the callback publicly.

1. Set up the gateway and confirm that it receives its sensors.
2. Add **Ecowitt** under **Settings → Devices & services**.
3. Note the displayed server address, path, and port.
4. In the Ecowitt app open **DIY Upload Servers → Customized**, or use **Weather Services → Customized** in the gateway web UI.
5. Select the Ecowitt protocol and enter the callback data. In the app, remove the first slash because the app adds it.
6. Save and wait for the first upload.

Entities can cover temperature, humidity, pressure, wind, UV, solar radiation, rain, soil moisture, air quality, lightning, battery status, and leaks. A pool thermometer appears when the gateway receives and uploads that supported sensor.

## Example 1: frost warning

```yaml
alias: Ecowitt - frost warning
triggers:
  - trigger: numeric_state
    entity_id: sensor.ecowitt_outdoor_temperature
    below: 1
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Frost risk"
      message: "Outdoor temperature has fallen below 1 C."
mode: single
```

## Example 2: pool is warm enough

```yaml
alias: Ecowitt - pool is ready
triggers:
  - trigger: numeric_state
    entity_id: sensor.ecowitt_pool_temperature
    above: 24
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Pool temperature"
      message: "Pool water is above 24 C."
mode: single
```

## Troubleshooting

No entities usually means a wrong callback path, port, or upload interval. A 404 commonly means the path does not match exactly. For missing sensor data, first check whether the gateway itself sees the sensor. Verify batteries, gateway network access, and firewall rules between VLANs. Restrict callback access to the gateway IP.

## Sources

- [Home Assistant: Ecowitt integration](https://www.home-assistant.io/integrations/ecowitt/)
- [Ecowitt product documentation](https://www.ecowitt.com/shop/goodsPage/1/49)
- [Ecowitt support and manuals](https://www.ecowitt.com/shop/support)
- [Home Assistant: Securing your installation](https://www.home-assistant.io/docs/configuration/securing/)
