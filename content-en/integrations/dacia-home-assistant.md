---
title: "Dacia in Home Assistant: vehicle status through My Dacia"
seoTitle: "Dacia and Home Assistant: battery, range and charging"
integrationName: "Dacia"
description: "Add a Dacia through the Renault integration and use available battery, range or charging data safely."
cas: "9 minutes read"
obtiznost: "Easy"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/dacia-home-assistant.png"
obrazek_alt: "Electric car outside a home with charging data in Home Assistant"
temata: ["Dacia", "Vehicle", "EV", "Charging", "Cloud"]
related: ["integrations/skoda-home-assistant", "integrations/tesla-fleet-home-assistant", "integrations/tesla-wall-connector-home-assistant"]
translationKey: "integrations.dacia-home-assistant"
---

**Dacia** is a virtual Home Assistant integration provided by the Renault integration, so setup and entities follow the Renault documentation. It uses a cloud account, and available data depends on the model, equipment, country and connected services enabled in My Dacia.

## Adding the vehicle

First confirm that the car and current data appear in the official My Dacia app. In Home Assistant, go to **Settings → Devices & services → Add integration → Dacia**, sign in with the same account and select the region. Review the entities actually created; not every model exposes traction-battery level, range, location or controls.

For an EV, battery level and range can be displayed on a dashboard and used for a low-charge warning. If charging status is available, an automation can report an interruption. Treat vehicle commands cautiously, add clear conditions and test them manually first.

## Privacy and troubleshooting

The cloud account can contain sensitive vehicle and journey data. Protect the password and Home Assistant backups, enable multi-factor authentication when offered, and restrict other users’ access. Updates are not instant, and this integration does not replace vehicle safety or diagnostics.

If the car does not appear, verify My Dacia, the account region and connected-service validity. A temporary cloud outage can produce stale or unavailable values. This article describes documented capabilities and is not a test of a particular car.

## Sources

- [Home Assistant: Dacia](https://www.home-assistant.io/integrations/dacia/)
- [Home Assistant: Renault](https://www.home-assistant.io/integrations/renault/)
- [Dacia: My Dacia](https://www.dacia.co.uk/my-dacia.html)
