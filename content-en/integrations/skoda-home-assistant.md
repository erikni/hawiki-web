---
title: "Škoda in Home Assistant: vehicle, battery, and charging status"
seoTitle: "Škoda and Home Assistant: MyŠkoda API monitoring"
integrationName: "Škoda"
description: "Connect a vehicle through the official MyŠkoda API, monitor battery, range and charging, and build safe notifications."
cas: "15 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-02"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/skoda-home-assistant.png"
obrazek_alt: "A European car connected through a secure cloud API to a Home Assistant dashboard"
temata: ["Škoda", "MyŠkoda", "Vehicle", "Charging", "Notifications"]
related: ["integrations/tesla-fleet-home-assistant", "guides/energy-dashboard", "help/internet-outage"]
translationKey: "integrations.skoda-home-assistant"
---

The **Škoda** integration imports vehicle data through the official MyŠkoda public API. It can report mileage, fuel or battery level, range, charging power and climate status. It is cloud polling and currently read-only: Home Assistant cannot start charging, operate climate, or lock the car through this integration.

You need an active Škoda Connect service, a vehicle registered in MyŠkoda, its 17-character VIN, and an API key generated under **Profile → Smart Home**. Each vehicle needs its own key.

## Setup and available data

Generate the key in MyŠkoda and copy it immediately because it cannot be displayed again. Add **Škoda** under **Settings → Devices & services** and enter the VIN and key.

Available sensors depend on model, powertrain, equipment, and active services. They can include odometer, fuel, battery state of charge, total and electric range, charging power and state, time to full charge, charge type, cabin target temperature, and remaining climate or auxiliary-heating time.

Home Assistant polls roughly every five minutes. The public API applies a per-VIN limit. Its current documentation mentions 20 requests per hour, but response headers are authoritative and the value can change. Avoid manual refresh loops.

## Data flow, privacy, and sensor meaning

Home Assistant sends the VIN and per-vehicle API key to Škoda's public cloud API. Responses can contain registration plate, mileage, energy state, and usage-related information. Enable diagnostic entities only when needed and review diagnostics before sharing them.

The per-vehicle key can be revoked independently, but it must still be protected like a password. Do not copy it into YAML, screenshots, or public logs. Because this is a cloud integration, a car without connectivity may produce stale or incomplete data. A missing field should not be treated as zero or false.

Charging-state values need context. `charging_interrupted` reports an unexpected stop but not necessarily its cause; `connect_cable` requests a cable, while `ready_for_charging` does not mean that energy is flowing. Range and time-to-full values are estimates and should not be the only condition for a critical journey.

Climate sensors are descriptive only. Target temperature is unavailable for some combustion vehicles, and an auxiliary-heating mode does not always prove that heating is currently running.

## Dashboard suggestions

Show fuel or battery level, the appropriate range, charging state and power, and time to full. Hide unsupported entities instead of substituting zero. Odometer is cumulative, while charging power is instantaneous; power alone does not represent energy delivered during the session.

## Example 1: interrupted charging

```yaml
alias: Škoda - charging interrupted
triggers:
  - trigger: state
    entity_id: sensor.skoda_charging_state
    to: "charging_interrupted"
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Škoda"
      message: "Vehicle charging was unexpectedly interrupted."
mode: single
```

## Example 2: low battery while at home

```yaml
alias: Škoda - low battery at home
triggers:
  - trigger: numeric_state
    entity_id: sensor.skoda_battery_state_of_charge
    below: 25
conditions:
  - condition: state
    entity_id: person.jane
    state: "home"
actions:
  - action: notify.mobile_app_phone
    data:
      title: "Škoda"
      message: "Vehicle battery is {{ states('sensor.skoda_battery_state_of_charge') }}%."
mode: single
```

Replace all entity IDs. A person's presence does not prove that the vehicle is home; add a reliable charger or arrival sensor if that distinction matters.

## Troubleshooting and limitations

For HTTP 429 or rate-limit errors, wait for the quota window to reset. If entities are unavailable, check MyŠkoda first, confirm internet access and verify that the relevant Škoda Connect service is active. An expired or revoked key requires a new key and re-adding the integration. A missing sensor often means that the vehicle, powertrain, equipment, or service does not provide it.

Remote controls are intentionally absent from the current integration. Its strength is straightforward, manufacturer-supported monitoring for dashboards and notifications; its trade-offs are cloud dependency, API limits, and feature availability tied to each vehicle's services.

Although Škoda's public API documentation describes some remote operations, the current Home Assistant integration does not expose them. This guide deliberately avoids custom REST calls that bypass the integration. Re-check the official integration documentation if that scope changes later.

## Sources

- [Home Assistant: Škoda integration](https://www.home-assistant.io/integrations/skoda/)
- [MyŠkoda Public API documentation](https://public.api.connect.skoda-auto.cz/docs)
- [MyŠkoda Public API rate limits](https://public.api.connect.skoda-auto.cz/problems/rate-limit-exceeded)
- [Škoda Connect](https://www.skoda-auto.com/connectivity/skoda-connect)

