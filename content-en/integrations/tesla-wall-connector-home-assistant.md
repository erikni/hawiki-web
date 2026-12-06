---
title: "Tesla Wall Connector in Home Assistant: local charging data"
seoTitle: "Tesla Wall Connector and Home Assistant: energy and power"
integrationName: "Tesla Wall Connector"
description: "Monitor a Tesla Gen 3 Wall Connector locally, understand charging sensors, and add energy use to the Energy dashboard."
cas: "9 minutes read"
obtiznost: "Easy"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/tesla-wall-connector-home-assistant.png"
obrazek_alt: "Wall-mounted EV charger connected to Home Assistant over home Wi-Fi"
temata: ["Tesla Wall Connector", "EV", "Charging", "Energy dashboard", "Local network"]
related: ["integrations/tesla-fleet-home-assistant", "integrations/tessie-home-assistant", "integrations/tesla-powerwall-home-assistant"]
translationKey: "integrations.tesla-wall-connector-home-assistant"
---

The **Tesla Wall Connector** integration monitors a third-generation Wall Connector over local Wi‑Fi. It needs no cloud account and polls about every 30 seconds. This is monitoring only: the Home Assistant documentation does not list controls for starting, stopping or changing charging current.

## Connection and sensors

First commission the Wall Connector on the home 2.4 GHz Wi‑Fi network according to Tesla’s guide, then reserve its IP address. In **Settings → Devices & services**, confirm a discovered device or choose **Add integration → Tesla Wall Connector** and enter its address.

Depending on the installation, entities include session and lifetime energy, total power, per-phase current and voltage, grid frequency, internal temperatures, contactor state, vehicle connection and Wi‑Fi signal. Select the correct single- or split-phase option because it changes the total-power calculation.

Lifetime energy can be added to the Energy dashboard as charger consumption. Confirm that the chosen kWh sensor keeps increasing and does not reset after each session. Use watts only for a live power card.

A practical automation can report the last session’s energy when the vehicle disconnects or warn about an unusual temperature. Do not automate electrical protection or commissioning limits; those belong to qualified installation work.

## Privacy and troubleshooting

Local polling keeps operational data inside the home network. Do not expose the charger to the internet and isolate it from untrusted devices. Tesla also recommends Wi‑Fi so the unit can receive firmware updates.

If it becomes unavailable, check the reserved address, 2.4 GHz coverage and router client isolation. Incorrect total power usually indicates the wrong phase option. The integration supports Gen 3; older generations do not provide this local interface. This article is based on documentation rather than measurements from a particular installation.

## Sources

- [Home Assistant: Tesla Wall Connector](https://www.home-assistant.io/integrations/tesla_wall_connector/)
- [Tesla: Gen 3 Wall Connector installation manual](https://www.tesla.com/sites/default/files/support/charging/Gen3_WallConnector_Installation_Manual.pdf)
