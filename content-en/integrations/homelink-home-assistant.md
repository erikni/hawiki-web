---
title: "HomeLink in Home Assistant: car buttons as triggers"
seoTitle: "HomeLink and Home Assistant: automations from the car"
integrationName: "HomeLink"
description: "Connect a Gentex HomeLink account and use supported vehicle buttons as Home Assistant automation triggers."
cas: "8 minutes read"
obtiznost: "Easy"
kontrola_zdroju: "2026-12-06"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/homelink-home-assistant.png"
obrazek_alt: "Driver using a vehicle button to trigger a smart-home routine"
temata: ["HomeLink", "Vehicle", "Automation", "Cloud"]
related: ["integrations/dacia-home-assistant", "integrations/tesla-fleet-home-assistant", "integrations/skoda-home-assistant"]
translationKey: "integrations.homelink-home-assistant"
---

The **HomeLink** integration connects Home Assistant to devices available in the Gentex HomeLink app. Its main purpose is not vehicle telemetry: programmed HomeLink buttons become device triggers for automations. A press in the car can turn on driveway lighting or start an arrival routine.

## Setup and use

You need a compatible HomeLink device configured in the official app and assigned to your account. Go to **Settings → Devices & services → Add integration → HomeLink**. Home Assistant redirects you to sign in and grant access, so the password is not entered directly into Home Assistant. Account devices are added automatically after the redirect.

Create the automation in the UI: choose the HomeLink device and button as the device trigger, then add actions. Device identifiers differ between installations, so a generic YAML example would not be portable.

For an arrival routine, turn on outside lighting only after sunset and for a limited time. Add another condition before opening a gate or unlocking anything, and test repeated presses. This integration does not expose location, fuel or other car telemetry.

## Cloud, security and troubleshooting

The integration uses cloud push, so it depends on internet access and the HomeLink service. Treat a button with sensitive actions like a remote control; avoid dangerous or irreversible actions without an additional check.

If a device is missing, verify it in the HomeLink app and confirm the account. Access changes may require reauthorization. This guide is based on documentation and has not been tested with every vehicle model.

## Sources

- [Home Assistant: HomeLink integration](https://www.home-assistant.io/integrations/gentex_homelink/)
- [HomeLink: compatibility and support](https://www.homelink.com/)
