---
title: "Netatmo in Home Assistant: setup and use"
seoTitle: "Netatmo in Home Assistant: setup and use"
integrationName: "Netatmo"
description: "Netatmo links supported weather stations, thermostats, valves, cameras and doorbells from a Netatmo account. Most data passes through the cloud, and entities vary by product and country."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/netatmo-home-assistant.png"
obrazek_alt: "Netatmo connected to Home Assistant"
temata: ["Netatmo", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/matter-home-assistant", "integrations/mqtt-home-assistant", "integrations/home-assistant-cloud-home-assistant"]
translationKey: "integrations.netatmo-home-assistant"
---

Netatmo links supported weather stations, thermostats, valves, cameras and doorbells from a Netatmo account. Most data passes through the cloud, and entities vary by product and country.

## Setup and capabilities

Add the integration and complete OAuth sign-in. Home Assistant Cloud can simplify webhooks; a self-hosted remote URL must be secure and correctly reachable.

Stations expose temperature, humidity, CO₂ and other readings, heating products create climate entities, and cameras provide relevant events. Confirm exact functions for the product.

## Use, security and troubleshooting

Recommend ventilation when CO₂ is high or reduce heating when a window is open. Camera events and presence are sensitive, so restrict users and protect the cloud account.

For errors, check the official app, authorization, webhook, public HTTPS URL and cloud status. Reauthorize after password or permission changes.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Netatmo](https://www.home-assistant.io/integrations/netatmo/)
- [Netatmo: developer documentation](https://dev.netatmo.com/apidocumentation)

