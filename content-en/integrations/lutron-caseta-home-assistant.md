---
title: "Lutron Caséta in Home Assistant: lights, shades and controls"
seoTitle: "Lutron Caséta and Home Assistant: local lighting control"
integrationName: "Lutron Caséta"
description: "Connect supported Lutron systems through a local bridge and control lights, shades, fans, scenes and keypad buttons."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/lutron-caseta-home-assistant.png"
obrazek_alt: "Lutron smart lighting and shades controlled locally from Home Assistant"
temata: ["Lutron Caséta", "Lighting", "Shades", "Local control", "Pico"]
related: ["integrations/philips-hue-home-assistant", "integrations/matter-home-assistant", "integrations/zha-home-assistant"]
translationKey: "integrations.lutron-caseta-home-assistant"
---

The **Lutron Caséta** integration connects Home Assistant to a local Lutron bridge. It supports Caséta, RA2 Select, RadioRA 3, HomeWorks QSX and Athena; older HomeWorks QS is not supported. Commands stay local, making everyday control fast and independent of a cloud round trip.

## Devices and setup

Depending on the system, dimmers and switches appear as lights, shades as covers, and fan controls as fans. Scenes, occupancy sensors, Pico remotes and keypad buttons can also be available as events or device triggers. Home Assistant can expose only what the bridge and Lutron project provide.

Complete commissioning in the official Lutron app or installer software first. Connect the bridge to a network reachable by Home Assistant and assign a DHCP reservation. Open **Settings → Devices & services** and confirm the discovered integration, or select **Add integration → Lutron Caséta** and follow the pairing flow.

Advanced manual configuration uses certificate and private-key files referenced from `configuration.yaml`. Use it only when the normal flow is unsuitable, and never commit key files to a public repository.

## Useful automations

- Use a Pico button for a leaving scene that turns off selected lights and closes shades. Test each action and keep physical controls operational.
- Let an occupancy sensor light a hallway only after dark, with an off delay so a brief loss of detection does not immediately turn it off.

Lutron scenes and Home Assistant scenes can coexist. Keep essential lighting behavior in Lutron where practical, so wall controls continue to work during Home Assistant maintenance.

## Security and troubleshooting

Do not expose the bridge or integration interface directly to the internet. VLANs must allow the required local discovery and traffic. If discovery fails, verify the address, network path and supported bridge model. A missing button or scene often needs to be corrected in the Lutron project first. Recheck entities and triggers after project changes.

## Sources

- [Home Assistant: Lutron Caséta integration](https://www.home-assistant.io/integrations/lutron_caseta/)
- [Lutron Caséta Wireless](https://www.casetawireless.com/us/en)
