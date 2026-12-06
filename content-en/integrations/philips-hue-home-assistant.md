---
title: "Philips Hue in Home Assistant: local lights, scenes and buttons"
seoTitle: "Philips Hue in Home Assistant: local lights, scenes and buttons"
integrationName: "Philips Hue"
description: "Philips Hue communicates locally with a Hue Bridge and exposes lights, rooms, zones, scenes and supported button events. Internet is not required for normal local control."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/philips-hue-home-assistant.png"
obrazek_alt: "Philips Hue connected to Home Assistant"
temata: ["Philips Hue", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/mqtt-home-assistant", "integrations/matter-home-assistant"]
translationKey: "integrations.philips-hue-home-assistant"
---

Philips Hue communicates locally with a Hue Bridge and exposes lights, rooms, zones, scenes and supported button events. Internet is not required for normal local control.

## Setup and capabilities

Connect a Bridge v2 or supported newer bridge. Confirm discovered Philips Hue in Settings, press the bridge button and complete pairing.

Hue scenes become Home Assistant scenes. Buttons and sensors can provide events or device triggers. Availability depends on firmware and device; the old round Bridge v1 is not a suitable modern base.

## Use, privacy and troubleshooting

Activate a scene at sunset or use a Hue button across systems. Home Assistant does not prevent use of the Hue app. Reserve the bridge address and never expose it directly to the internet.

For setup errors, check network, firmware and the pairing-button step. When replacing a bridge, follow Signify migration guidance and then review entities and automations.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Philips Hue](https://www.home-assistant.io/integrations/hue/)
- [Philips Hue: support](https://www.philips-hue.com/en-us/support)

