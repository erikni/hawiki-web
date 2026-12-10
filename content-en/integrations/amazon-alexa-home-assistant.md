---
title: "Amazon Alexa in Home Assistant: voice control for your home"
seoTitle: "Amazon Alexa and Home Assistant: secure device linking"
integrationName: "Amazon Alexa"
description: "Expose selected Home Assistant devices to Alexa through Home Assistant Cloud or a manually built Alexa Smart Home Skill."
cas: "12 minutes read"
obtiznost: "Intermediate to advanced"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/amazon-alexa-home-assistant.png"
obrazek_alt: "Alexa controlling selected Home Assistant devices through a secured cloud connection"
temata: ["Amazon Alexa", "Voice control", "Home Assistant Cloud", "Smart Home Skill", "Privacy"]
related: ["integrations/home-assistant-cloud-home-assistant", "integrations/alexa-devices-home-assistant", "integrations/google-gemini-home-assistant"]
translationKey: "integrations.amazon-alexa-home-assistant"
---

The **Amazon Alexa** integration exposes selected Home Assistant devices to Alexa. This is the opposite direction from Alexa Devices, which imports supported Echo devices into Home Assistant. Here, a phrase such as “turn on the lamp” returns through the integration to the matching Home Assistant entity.

## Home Assistant Cloud

For most households, the paid Home Assistant Cloud service from Nabu Casa is the simplest route. After its trial it avoids a custom domain, certificates, port forwarding and an AWS account. Open **Settings → Home Assistant Cloud → Alexa**, link the Amazon account and select the entities to expose.

Do not expose everything by default. Start with lights, ordinary plugs and scenes that are safe if triggered accidentally. Locks, garage doors, alarms and sensitive sensors require careful access decisions and a PIN where the platform supports one.

## Manual alternatives

Home Assistant documents Alexa Smart Home Skill, Custom Skill, Flash Briefing and Emulated Hue options. A manual Smart Home Skill needs Amazon Developer and AWS accounts, a Lambda function and a securely reachable Home Assistant instance. Custom skills and briefings require public HTTPS on port 443. This is an advanced setup with ongoing certificate, permission and cloud maintenance.

After linking, ask the Alexa app to discover devices. Clear, unique names reduce confusion between rooms.

## Uses and troubleshooting

- Expose one “evening” scene instead of several technical light entities.
- Voice-control a plug only when remotely starting its appliance is safe.

If discovery fails, check exposure, supported domains, account linking and device rediscovery. Duplicates often mean both Home Assistant and a manufacturer skill expose the same device; choose one path. Commands pass through Amazon and, depending on the method, Nabu Casa or your AWS infrastructure. Review the exposed-entity list regularly.

## Sources

- [Home Assistant: Amazon Alexa integration](https://www.home-assistant.io/integrations/alexa/)
- [Amazon Alexa Smart Home Skill API](https://developer.amazon.com/en-US/docs/alexa/smarthome/understand-the-smart-home-skill-api.html)
