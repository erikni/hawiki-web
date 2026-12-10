---
title: "Fronius in Home Assistant: local inverter data"
seoTitle: "Fronius and Home Assistant: local solar monitoring"
integrationName: "Fronius"
description: "Connect a Fronius inverter through the local Solar API and monitor production, meters, batteries and Energy dashboard data."
cas: "11 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/fronius-home-assistant.png"
obrazek_alt: "A Fronius solar inverter providing local energy data to Home Assistant"
temata: ["Fronius", "Solar", "Solar API", "Energy dashboard", "Local data"]
related: ["integrations/enphase-envoy-home-assistant", "integrations/solaredge-modbus-home-assistant", "integrations/solax-power-home-assistant"]
translationKey: "integrations.fronius-home-assistant"
---

The **Fronius** integration reads an inverter or data logger on the local network through the Fronius Solar API. Routine readings do not require a cloud service. Depending on the installation, production, consumption, grid flow, storage, meters and Ohmpilot data can appear in one energy overview.

## Supported equipment and preparation

Home Assistant lists Agilo, Eco, Galvo, GEN24, IG Plus, Primo, Symo, Symo Hybrid, Tauro and Verto models with an integrated Datamanager or Datalogger Web. Accessories appear only when they are connected and exposed by the inverter.

Give the inverter a DHCP reservation. On GEN24 firmware 1.14.1 and later, enable **Solar API** in the inverter web interface. Leave electrical and installer settings to someone who understands the installation; this integration does not replace inverter commissioning.

Open **Settings → Devices & services** and confirm the discovered Fronius system. Otherwise select **Add integration → Fronius** and enter its IP address or host name. Optional Modbus TCP on port 502 exposes additional SunSpec data such as individual string readings. Enable it only when needed and keep it protected on the local network.

## Data and Energy dashboard

Power-flow data updates about every ten seconds, inverter, meter and storage data every minute, and data logger values about hourly. These different intervals are expected.

For the Energy dashboard, choose cumulative energy sensors measured in kWh rather than instantaneous power in W. Verify import, export, production and consumption names against the physical meter wiring before saving them.

- Use a stable export value to delay a water heater, with a minimum duration and a safety condition.
- Compare daily production with your own history, but remember that a weather-related fall does not prove a panel fault.

## Security and troubleshooting

Keep Solar API and Modbus reachable only from a trusted local network. Some systems can expose control features, but availability depends on the model and configuration. Do not change inverter limits without understanding grid and installer requirements.

For connection errors, check the address, the Solar API switch and inter-VLAN access. Reversed power signs or missing consumption often point to meter direction or configuration. After firmware updates, confirm values in the Fronius web interface before changing Home Assistant.

## Sources

- [Home Assistant: Fronius integration](https://www.home-assistant.io/integrations/fronius/)
- [Fronius Solar API JSON](https://www.fronius.com/en/solar-energy/installers-partners/technical-data/all-products/system-monitoring/open-interfaces/fronius-solar-api-json-)
