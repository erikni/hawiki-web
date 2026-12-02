---
title: "myUplink in Home Assistant: heat pumps, cloud, and operation"
seoTitle: "myUplink and Home Assistant: NIBE monitoring and control"
integrationName: "myUplink"
description: "Connect myUplink and a heat pump to Home Assistant, configure OAuth, monitor operation, and automate supported controls safely."
cas: "15 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/myuplink-home-assistant.png"
obrazek_alt: "A heat pump connected through a secure cloud to Home Assistant and temperature monitoring"
temata: ["myUplink", "NIBE", "Heat pump", "OAuth", "Energy"]
related: ["guides/heating-by-mode", "guides/energy-dashboard", "help/internet-outage"]
translationKey: "integrations.myuplink-home-assistant"
---

The **myUplink** integration reads data and supported controls from equipment connected to the myUplink cloud. NIBE heat pumps are a common example, but available entities depend on the exact product and the data its manufacturer exposes.

This is cloud polling. Home Assistant needs internet, a myUplink account, and an OAuth application. Writable `switch`, `select`, or `number` entities may require a valid myUplink subscription.

## Setup

1. Register at [myUplink](https://myuplink.com/register) and confirm that the equipment is visible.
2. Create an application at [myUplink Applications](https://dev.myuplink.com/apps).
3. Use `https://my.home-assistant.io/redirect/oauth` as the callback URL.
4. Add **myUplink** under **Settings → Devices & services** and enter the Client ID and Client Secret.
5. Sign in and grant access.

Without My Home Assistant, use `<HOME_ASSISTANT_URL>/auth/external/callback` and open Home Assistant through the same URL during authorization.

Depending on the system, Home Assistant can create temperatures, energy and runtime sensors, connectivity and alarm binary sensors, writable values and selections, and firmware information. Firmware is installed through myUplink, not Home Assistant. Disable unneeded entities when an installation exposes hundreds of data points.

## Example 1: low hot-water reserve

```yaml
alias: myUplink - low hot-water reserve
triggers:
  - trigger: numeric_state
    entity_id: sensor.nibe_tank_temperature
    below: 42
    for: "00:10:00"
conditions: []
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Hot water"
      message: "The tank temperature is below 42 C."
mode: single
```

## Example 2: active heat-pump alarm

```yaml
alias: myUplink - active heat-pump alarm
triggers:
  - trigger: state
    entity_id: binary_sensor.nibe_alarm
    from: "off"
    to: "on"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Heat-pump alarm"
      message: "myUplink reports an active alarm. Check the equipment and app."
mode: single
```

Replace the example IDs. Select thresholds according to the equipment and installer guidance. Home Assistant does not replace the appliance's safety controls.

## Troubleshooting and safe control

Check internet access, myUplink service status, OAuth permissions, and the equipment's cloud connection. Missing writable entities can be caused by the model, account rights, or subscription. API updates are not real-time.

Test a writable parameter manually before automating it. Avoid rapid writes and loops between a Home Assistant automation and a myUplink schedule. Contact qualified service for serious alarms.

## Sources

- [Home Assistant: myUplink integration](https://www.home-assistant.io/integrations/myuplink/)
- [myUplink developer portal](https://dev.myuplink.com/)
- [Works with myUplink](https://myuplink.com/works-with-myuplink)
- [Home Assistant: Application Credentials](https://www.home-assistant.io/integrations/application_credentials/)
