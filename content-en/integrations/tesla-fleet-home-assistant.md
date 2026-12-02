---
title: "Tesla Fleet in Home Assistant: direct API, keys, and control"
seoTitle: "Tesla Fleet and Home Assistant: official API setup"
integrationName: "Tesla Fleet"
description: "Register a Tesla Fleet API application, host its public key, connect OAuth, monitor usage, and automate navigation and charging."
cas: "20 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-02"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/tesla-fleet-home-assistant.png"
obrazek_alt: "A Tesla vehicle connected to Home Assistant through signed API commands and a secure cloud"
temata: ["Tesla Fleet", "Fleet API", "Electric vehicle", "OAuth", "Charging"]
related: ["integrations/tessie-home-assistant", "guides/tesla-teslamate", "integrations/matter-home-assistant"]
translationKey: "integrations.tesla-fleet-home-assistant"
---

The **Tesla Fleet** integration uses Tesla's official Fleet API without an intermediary service. It can expose vehicles, energy sites, and Wall Connectors, but setup requires a Tesla Developer Application, OAuth credentials, an HTTPS domain, and public-key hosting.

Fleet API uses pay-per-use billing. Tesla provides a monthly credit for personal and small applications, but you should configure a billing limit and monitor usage. Home Assistant normally polls an awake vehicle about every ten minutes to remain economical and reduce unnecessary wake-ups.

## Requirements and setup

Create an application in the Tesla Developer Dashboard, enable Authorization Code and Machine-to-Machine, and use `https://my.home-assistant.io/redirect/oauth` as the redirect URI. Select only required scopes: Vehicle Information, Location and Commands for vehicles, and the corresponding Energy Product scopes when needed.

You also need an HTTPS domain serving the public key at:

`/.well-known/appspecific/com.tesla.3p.public-key.pem`

Add **Tesla Fleet** under **Settings → Devices & services**, enter the client credentials, authorize the account, select the region, and provide the domain. Install the virtual key on each newer vehicle using the Tesla app. Never publish the private key.

The integration exposes battery, range, charging, location, temperatures, climate, locks, covers, charging controls and Sentry Mode according to vehicle support. Energy sites provide solar, grid, home-load and battery data; Wall Connectors provide state and power.

## Keys, command signing, and entities

Client ID and Client Secret identify the developer application, while OAuth records the user's consent for selected scopes. The public/private key pair serves another purpose: newer vehicles validate signed commands against the authorized virtual key. Host only the public key. The private key must remain in Home Assistant.

If the private key is exposed, generate a new pair and remove the old virtual key from every vehicle. Rotating only the client secret may not revoke a key already installed in the car.

A command can still fail with valid credentials when the car is asleep, offline, in an incompatible state, or lacks the feature. Charging cannot start without usable external power, and several controls require the vehicle to be parked.

Start with battery, range, charging power, time-to-full, location and temperature sensors. Enable additional disabled entities only when needed. Notifications and navigation are safer first automations than unattended unlock, trunk, or remote-driving workflows. Protect Home Assistant accounts with access to vehicle controls using strong authentication.

## Billing without surprises

Tesla bills categories such as data, commands, and wakes. Configure a conservative billing limit and monitor usage in the Developer Dashboard. Some client-error responses are still billable, so never retry a failing command in a tight loop. Shorter polling also affects vehicle sleep and may consume both API credit and battery energy.

## Example 1: navigate to the next appointment

```yaml
alias: Tesla Fleet - navigate to next appointment
triggers:
  - trigger: calendar
    entity_id: calendar.personal
    event: start
    offset: "-0:30:0"
conditions:
  - condition: template
    value_template: "{{ trigger.calendar_event.location | default('', true) != '' }}"
actions:
  - action: tesla_fleet.navigate_to_destination
    data:
      device_id: REPLACE_DEVICE_ID
      destination: "{{ trigger.calendar_event.location }}"
mode: single
```

## Example 2: charging-complete notification

```yaml
alias: Tesla Fleet - charging complete
triggers:
  - trigger: state
    entity_id: sensor.my_tesla_charging
    from: "Charging"
conditions:
  - condition: numeric_state
    entity_id: sensor.my_tesla_battery_level
    above: 79
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Tesla"
      message: "Charging ended at {{ states('sensor.my_tesla_battery_level') }}%."
mode: single
```

Check your entity's real state values before using the second example.

## Security and troubleshooting

Limit OAuth scopes, protect the private key, and publish only the public key. Configure a billing ceiling and avoid aggressive polling: vehicle wakes cost API credit and battery energy. Older pre-2021 Model S/X vehicles need special sleep handling.

For setup failures, verify the exact public-key URL, certificate, application domain, scopes, and virtual-key installation. Tesla may reject some dynamic-domain suffixes without a clear validation message. China-region accounts are not currently supported by this integration.

Separate troubleshooting by phase. OAuth failures point to redirect URI or client credentials; an empty device list points to region or scopes; working sensors with failed commands point to signing, virtual-key installation, or vehicle state.

Tesla Fleet suits users who want the official direct API and accept the more involved key and billing setup. Tessie is easier but adds a paid intermediary. TeslaMate focuses on local trip and charging history.

## Sources

- [Home Assistant: Tesla Fleet integration](https://www.home-assistant.io/integrations/tesla_fleet/)
- [Tesla Fleet API](https://developer.tesla.com/docs/fleet-api/)
- [Tesla Fleet API authentication](https://developer.tesla.com/docs/fleet-api/authentication/overview)
- [Tesla Fleet API billing and limits](https://developer.tesla.com/docs/fleet-api/billing-and-limits)

