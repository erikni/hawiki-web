---
title: "Enphase Envoy in Home Assistant: local solar data"
seoTitle: "Enphase Envoy and Home Assistant: local solar monitoring"
integrationName: "Enphase Envoy"
description: "Connect an IQ Gateway or Envoy locally and monitor production, consumption, grid flow and batteries when the installation provides those measurements."
cas: "11 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/enphase-envoy-home-assistant.png"
obrazek_alt: "A solar home with a local connection between an Enphase IQ Gateway and Home Assistant"
temata: ["Enphase Envoy", "Solar", "Local data", "Energy dashboard", "Battery"]
related: ["integrations/fronius-home-assistant", "integrations/solaredge-home-assistant", "integrations/solax-power-home-assistant"]
translationKey: "integrations.enphase-envoy-home-assistant"
---

The **Enphase Envoy** integration connects Home Assistant directly to an IQ Gateway or older Envoy on the local network. It is useful for regular solar monitoring without routing every reading through a cloud service. The available data depends on the installation: a basic system reports production, while metering transformers can add house consumption, grid flow and other values.

## Preparation and setup

The gateway must be commissioned, reachable over IPv4 and connected to a network that Home Assistant can access. Firmware older than 3.9 is unsupported because it lacks the required REST interface. Give the gateway a stable address with a DHCP reservation.

Open **Settings → Devices & services** and confirm the discovered Enphase device. If it is not discovered, select **Add integration → Enphase Envoy** and enter its address. Firmware 7 and later uses an Enphase authorization token. Home Assistant can normally obtain it from Enphase account credentials; accounts protected by multi-factor authentication may require a manually generated token. The token is valid for one year, so check renewal when authentication later fails.

## Sensors and practical uses

Depending on the equipment, Home Assistant creates sensors for production, house consumption, grid import and export, battery storage, a generator or Enpower equipment. Missing entities do not necessarily indicate an integration fault. Compare them with the physical meters and the Enphase configuration first; software cannot add a current transformer that is not installed.

Choose a suitable cumulative kWh sensor under **Settings → Dashboards → Energy**. Observe it for several days and confirm that it increases correctly and survives a restart before relying on long-term statistics.

- Build a low-production alert only after allowing for weather and seasonal changes.
- Start a surplus load from a real grid-export sensor and add a delay so passing clouds do not rapidly switch the load.

## Privacy and troubleshooting

Routine readings stay on the local network, although newer authentication may contact Enphase to obtain the token. Keep account credentials out of public YAML and repositories. Treat this integration primarily as monitoring; do not assume that it controls the battery or inverter.

If discovery fails, check the IPv4 address, reachability from Home Assistant and any VLAN firewall rules. A zero consumption value often points to missing or incorrectly configured current transformers. After a firmware update, inspect the integration log and renew the token if needed.

## Sources

- [Home Assistant: Enphase Envoy integration](https://www.home-assistant.io/integrations/enphase_envoy/)
- [Enphase IQ Gateway documentation](https://enphase.com/installers/resources/documentation)
