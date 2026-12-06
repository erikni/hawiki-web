---
title: "GoodWe in Home Assistant: local inverter data"
seoTitle: "GoodWe and Home Assistant: local solar and battery data"
integrationName: "GoodWe Inverter"
description: "Connect a supported GoodWe inverter locally and use solar, grid and battery data in the Energy dashboard."
cas: "11 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/goodwe-inverter-home-assistant.png"
obrazek_alt: "GoodWe inverter, solar panels and home battery connected to Home Assistant"
temata: ["GoodWe", "Solar", "Battery", "Energy dashboard", "Local network"]
related: ["integrations/growatt-home-assistant", "integrations/solax-power-home-assistant", "integrations/solaredge-modbus-home-assistant"]
translationKey: "integrations.goodwe-inverter-home-assistant"
---

The **GoodWe Inverter** integration reads a supported inverter over the local network. Supported families include ET, EH, BT, BH, ES, EM, DT, MS, D-NS, XS and BP, while available entities depend on the model, firmware, meter and battery. Local access avoids a dependency on the SEMS cloud.

## Setup

Connect the inverter or communication module to a network reachable from Home Assistant and reserve its IP address. Communication normally uses UDP port 8899. Some newer modules require Modbus TCP to be enabled in SolarGo and current ARM firmware, so follow the instructions for the exact dongle.

Go to **Settings → Devices & services → Add integration → GoodWe Inverter**, enter the IP address and finish setup. Compare live power and totals with SEMS or the inverter display. The default polling interval is ten seconds. If local polling occasionally conflicts with SEMS, the Home Assistant documentation recommends increasing it to 30–60 seconds.

For ET and EH models, the documented Energy dashboard choices include Meter Total Energy Export and Import, Total PV Generation, and Total Battery Charge and Discharge. Choose cumulative kWh sensors rather than instantaneous watts. Other families can use different names.

Sustained surplus can start water heating or EV charging. Add several minutes of delay and a margin for normal household load. Do not change protected grid or battery parameters without the manufacturer’s or installer’s guidance.

## Security and troubleshooting

Never expose the inverter to the internet. Keep it on a trusted IoT network and allow access only from Home Assistant. If setup fails, verify the address, Wi‑Fi signal, port 8899 and communication-module settings. Missing grid flow often points to the meter or a model that does not publish that value. This guide describes documented behavior and is not a test of a particular installation.

## Sources

- [Home Assistant: GoodWe integration](https://www.home-assistant.io/integrations/goodwe/)
- [GoodWe: SEMS and support](https://en.goodwe.com/sems)
