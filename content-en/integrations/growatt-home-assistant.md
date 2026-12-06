---
title: "Growatt in Home Assistant: cloud solar monitoring"
seoTitle: "Growatt and Home Assistant: solar, battery and Energy"
integrationName: "Growatt"
description: "Connect a Growatt account, monitor solar and battery data, configure the Energy dashboard, and automate safely."
cas: "10 minutes read"
obtiznost: "Easy"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/growatt-home-assistant.png"
obrazek_alt: "Solar panels, inverter and battery connected through the cloud to Home Assistant"
temata: ["Growatt", "Solar", "Battery", "Energy dashboard", "Cloud"]
related: ["integrations/goodwe-inverter-home-assistant", "integrations/solax-power-home-assistant", "integrations/solaredge-home-assistant"]
translationKey: "integrations.growatt-home-assistant"
---

The **Growatt** integration imports data from a Growatt account. It is a cloud connection rather than direct local access, so updates stop when either the internet connection or Growatt service is unavailable. The entities depend on the inverter, plant, battery and sign-in method.

## Preparation and setup

You need a working Growatt account with a plant visible in ShinePhone or the web portal. Home Assistant supports a username and password or an API token. Prefer the token when your account and inverter support it; it is available as API Key in the web account settings. Some models are not supported by the token API, in which case regular account credentials are required.

Go to **Settings → Devices & services → Add integration → Growatt**, choose the sign-in method and select the correct regional server. A wrong region is a common reason for failed login or an empty plant list. Complete plant selection, then review entity units and availability for several hours.

For the Energy dashboard, select cumulative energy sensors in kWh, such as total production, grid import and export, and battery charge or discharge. Instantaneous power in watts belongs on a normal dashboard card, not in an energy-total field. Compare names and signs with the official Growatt portal before relying on them.

A useful automation can warn when production remains unavailable during daylight or enable a flexible load after sustained export. Add a delay and margin so passing clouds do not cause rapid switching. Controls vary by device; check the manual for the exact inverter before changing operating modes.

## Privacy and troubleshooting

Credentials or a token grant access to account energy data. Protect backups, use a unique password and revoke a token if it may have leaked. The ShinePhone sign-in route can be rate-limited, so avoid running several tools that repeatedly query the same account.

If data is missing, verify the region, account permissions and whether the plant works in the official app. Zero production at night is expected; compare prolonged daytime gaps with the Growatt portal. This guide is based on documentation and has not been tested on every inverter model.

## Sources

- [Home Assistant: Growatt integration](https://www.home-assistant.io/integrations/growatt_server/)
- [Growatt: OpenAPI](https://www.growatt.com/support/openapi)
