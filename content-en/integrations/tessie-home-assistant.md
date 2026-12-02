---
title: "Tessie in Home Assistant: Tesla without your own Fleet API app"
seoTitle: "Tessie and Home Assistant: Tesla charging and automation"
integrationName: "Tessie"
description: "Connect Tesla vehicles and energy products through Tessie, configure the token and virtual key, and automate climate and charging."
cas: "18 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-02"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/tessie-home-assistant.png"
obrazek_alt: "An electric car and home battery connected through a secure cloud service to Home Assistant"
temata: ["Tessie", "Tesla", "Electric vehicle", "Charging", "Automation"]
related: ["integrations/tesla-fleet-home-assistant", "guides/tesla-teslamate", "integrations/spotify-home-assistant"]
translationKey: "integrations.tessie-home-assistant"
---

The **Tessie** integration connects Home Assistant to Tesla vehicles and energy products associated with a paid Tessie subscription. It provides a simpler setup than registering your own Tesla Fleet API application, but adds Tessie as another cloud service handling sensitive vehicle data.

You need an active Tessie subscription, a developer access token, and—on most newer vehicles—a Tesla Virtual Key for signed commands. Treat the token as a password: it can expose location, lock state, driving information, and remote controls.

## Setup

1. Connect your Tesla account in Tessie.
2. Create and securely store a developer access token.
3. Follow Tessie's prompt to install a Tesla Virtual Key when command signing is required.
4. Add **Tessie** under **Settings → Devices & services** in Home Assistant and enter the token.

The integration supports Tesla vehicles and energy products including Powerwall and solar equipment. Available entities depend on the model, equipment, firmware, permissions, and Tessie plan. Vehicle data is polled from Tessie's cache about every 10 seconds; energy products use separate update intervals.

## Data flow, permissions, and entities

Tessie stores and brokers data obtained through Tesla services. Home Assistant authenticates with the Tessie token rather than your Tesla password. This makes setup and cached updates convenient, but it means another provider handles location, driving, charging, and device-control data.

Tesla access is divided into scopes. Vehicle Information covers status, Vehicle Location covers precise position, Vehicle Commands enables controls, and Vehicle Charging Management covers charging. Energy products have separate information and command scopes. If a sensor works but its matching control fails, check scopes and virtual-key setup before changing the automation.

The virtual key is different from the API token. Tessie signs commands with its private key, and the vehicle validates the corresponding authorized key. Removing that key from the vehicle revokes Tessie's command access.

Review the actual entities on the Tessie device page before copying examples. Confirm charging binary-sensor states, the correct charging switch, climate temperature support, disabled diagnostic sensors, and clear names when multiple vehicles exist. Avoid unattended unlock, trunk, or keyless-driving automations based on a single weak condition; climate, charging, and notifications are safer starting points.

## Example 1: precondition before departure

```yaml
alias: Tessie - precondition before work
triggers:
  - trigger: time
    at: "07:45:00"
conditions:
  - condition: time
    weekday: [mon, tue, wed, thu, fri]
actions:
  - action: climate.turn_on
    target:
      entity_id: climate.my_tesla
    data:
      temperature: 21
mode: single
```

## Example 2: start off-peak charging

```yaml
alias: Tessie - start off-peak charging
triggers:
  - trigger: time
    at: "23:00:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.my_tesla_battery_level
    below: 80
  - condition: state
    entity_id: binary_sensor.my_tesla_battery_charging
    state: "off"
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.my_tesla_charge
mode: single
```

Replace every example entity ID with entities from your installation. A failed charging command may simply mean that the cable is disconnected or the vehicle is unavailable.

## Troubleshooting and trade-offs

Test a failing command in the Tessie app first; it can identify missing scopes or virtual-key setup. Reauthorize the Tesla connection if location, commands, charging management, or energy permissions are absent. Some fields update at a frequency determined by the Tessie subscription. Changing the API token currently requires removing and re-adding the integration.

Avoid unnecessary commands and manual refreshes because waking a sleeping car consumes energy. Diagnostic downloads may contain complete API data and should be reviewed before sharing.

Tessie is the convenient option with extensive entities and commands. Tesla Fleet removes the additional service but requires developer registration, a domain, keys, and API billing. TeslaMate is better suited to long-term driving and charging history.

Choose according to the goal: Tessie is convenient for unified vehicle and energy control, Tesla Fleet offers direct official API access with more setup responsibility, and TeslaMate emphasizes locally stored history rather than a full command surface.

## Sources

- [Home Assistant: Tessie integration](https://www.home-assistant.io/integrations/tessie/)
- [Tessie Developer API](https://help.tessie.com/article/65-developer-api)
- [Tesla Fleet API](https://developer.tesla.com/docs/fleet-api/)

