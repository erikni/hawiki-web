---
title: "Tado in Home Assistant: setup and use"
seoTitle: "Tado in Home Assistant: setup and use"
integrationName: "Tado"
description: "Tado connects heating zones, thermostats and supported hot-water controls through the Tado cloud. State and control depend on account, product and services in the home."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/tado-home-assistant.png"
obrazek_alt: "Tado connected to Home Assistant"
temata: ["Tado", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/matter-home-assistant", "integrations/mqtt-home-assistant", "integrations/home-assistant-cloud-home-assistant"]
translationKey: "integrations.tado-home-assistant"
---

Tado connects heating zones, thermostats and supported hot-water controls through the Tado cloud. State and control depend on account, product and services in the home.

## Setup and capabilities

Add Tado under Settings → Devices & services and complete the current sign-in flow. Home Assistant creates climate entities and available temperature, humidity or presence sensors.

A setpoint change can create a manual schedule override. Check its duration and return-to-schedule behavior before automating. Polling and cloud APIs have limits, so avoid unnecessary rapid changes.

## Use, security and troubleshooting

Useful routines reduce heating for an open window or change presence mode. Tado Auto-Assist is a paid Tado feature and is not automatically replaced by the Home Assistant integration.

If unavailable, check the app, account, cloud and reauthentication. Do not rapidly cycle boiler values; preserve the heating system's safety logic.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Tado](https://www.home-assistant.io/integrations/tado/)
- [Tado: support](https://support.tado.com/)

