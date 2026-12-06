---
title: "Home Connect in Home Assistant: Bosch and Siemens appliances"
seoTitle: "Home Connect in Home Assistant: Bosch and Siemens appliances"
integrationName: "Home Connect"
description: "Home Connect links supported appliances from BSH brands through the cloud. Sensors and actions depend on appliance type, model, country and manufacturer safety restrictions."
cas: "10 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/home-connect-home-assistant.png"
obrazek_alt: "Home Connect connected to Home Assistant"
temata: ["Home Connect", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrations/openai-home-assistant", "integrations/mqtt-home-assistant", "integrations/matter-home-assistant"]
translationKey: "integrations.home-connect-home-assistant"
---

Home Connect links supported appliances from BSH brands through the cloud. Sensors and actions depend on appliance type, model, country and manufacturer safety restrictions.

## Setup and capabilities

First add the appliance to the official Home Connect app. Add the integration in Home Assistant and complete OAuth sign-in; the password is not entered directly into Home Assistant.

Entities can include program status, door state and remaining time. Some programs only start when remote control is enabled on the appliance; safety interlocks cannot be bypassed.

## Use, privacy and troubleshooting

Useful automations announce a finished dishwasher or an open refrigerator. Use remote start for ovens or other risky appliances only according to manufacturer guidance and with awareness at home.

If an action fails, check the app, remote-start state, door, selected program and cloud service. Reauthorize after account changes.

+
## Checks before automating

Before running a regular automation, observe entity availability and real values for several days. Test behavior after a Home Assistant restart, internet outage or address change. Begin control testing with a reversible, safe action and manually verify anything that affects a critical device.

- Replace entity IDs with values from your own installation rather than copying screenshots.
- Add a delay or condition so a brief outage does not create repeated commands.
- Never store account secrets, tokens or pairing codes in a public repository.
- After firmware or integration updates, review entities and logs before relying on the automation again.

When comparing alternatives, consider local operation, available entities, remote access and maintenance. An integration does not replace the product's safety functions, official application or qualified installation work.


## Sources

- [Home Assistant: Home Connect](https://www.home-assistant.io/integrations/home_connect/)
- [Home Connect: developer documentation](https://api-docs.home-connect.com/)

