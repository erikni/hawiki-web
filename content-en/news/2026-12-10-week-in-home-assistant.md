---
title: "This week in Home Assistant: a patch and open e-paper"
description: "News for 3–9 December 2026: Home Assistant 2026.12.1, fixes for template covers and local AI, and a permanent home for the open OpenDisplay standard."
cas: "4 minutes"
obtiznost: "Roundup"
kontrola_zdroju: "2026-12-10"
stav: "Verified against official sources"
translationKey: "news.week-2026-12-10"
temata: [Home Assistant, News, Update, AI, OpenDisplay, E-paper, Bluetooth]
obrazek: "/assets/images/novinky-2026-12-10.png"
obrazek_alt: "Illustration of a local smart home with an e-paper display and a safe update symbol"
---
## The first fixes for the December release

This roundup covers 3–9 December 2026 and follows the [previous edition](/news/2026-12-01-week-in-home-assistant/). The main Home Assistant 2026.12 release arrived on 2 December, just before this period. Maintenance release **2026.12.1** followed on 7 December. Its change list matters most to households that moved to the December series straight away.

The patch restores tilt options for template covers, brings back missing SwitchBot Cloud remotes and fixes the recovery of iCloud sessions rejected during setup. Shelly media folders now display the correct logo. A fix for local conversation models using `llama.cpp` handles every tool-call fragment delivered in one streamed chunk. In practical terms, this reduces the chance of a local AI assistant missing part of the requested action. It is a bug fix, not a new model generation.

## What Home Assistant 2026.12 adds at home

The December release is useful context for the patch. It introduces more consistent triggers for single, double and multiple presses on supported physical buttons. You no longer have to find a differently named event for every brand, although support still depends on the integration. ESPHome voice satellites gain timer-list entities that can appear on a dashboard card and be controlled from automations.

Home Assistant also expands the tools available to AI assistants and MCP clients. An administrator can let a trusted assistant add integrations or organise areas and labels. Those management tools can change the system, so they belong on a dedicated administrator assistant. A smaller device-control tool set is the safer choice for everyday household use.

## OpenDisplay gets a permanent home

On 3 December, the Open Home Foundation became the steward of **OpenDisplay**, an open standard donated by its creators. The standard gives different e-paper displays and applications a shared way to communicate instead of requiring a separate closed system for every brand. Home Assistant already includes an integration that can send images from automations and scripts to supported displays over Bluetooth Low Energy.

For a household, e-paper is attractive because it consumes very little power and remains readable without a permanently lit screen. A display can show the weather, medication reminders or a simple home status. It does need a Bluetooth adapter capable of active connections or a compatible ESPHome Bluetooth proxy. A Shelly Bluetooth proxy cannot be used for this job because it does not support active BLE connections.

## What else we checked

The official sources checked for 3–9 December show no new stable Home Assistant OS or ESPHome release, stable Shelly firmware, new Home Assistant feature for UniFi, or new Works with Home Assistant partnership. UniFi published its own product updates, but those announcements alone do not establish new support in Home Assistant.

## Sources

- [Home Assistant 2026.12 release notes](https://www.home-assistant.io/blog/2026/12/02/release-202612/)
- [Home Assistant Core 2026.12.1 on GitHub](https://github.com/home-assistant/core/releases/tag/2026.12.1)
- [Open Home Foundation – A new home for OpenDisplay](https://www.openhomefoundation.org/blog/a-new-home-for-opendisplay/)
- [Home Assistant – OpenDisplay integration](https://www.home-assistant.io/integrations/opendisplay/)
- [OpenDisplay protocol documentation](https://www.opendisplay.org/protocol/index.html)
- [Shelly Gen2+ firmware changelog](https://shelly-api-docs.shelly.cloud/gen2/changelog/)
- [Home Assistant – Works with Home Assistant](https://www.home-assistant.io/blog/categories/works-with-home-assistant/)
- [Home Assistant OS releases](https://github.com/home-assistant/operating-system/releases)

