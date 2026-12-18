---
title: "This week in Home Assistant: a critical fix and a new home for WLED"
description: "News for 11–17 December 2026: the essential Home Assistant 2026.12.2 update, WLED joining the Open Home Foundation, and ESPHome 2026.12.0 and 2026.12.1."
cas: "4 minutes"
obtiznost: "Roundup"
kontrola_zdroju: "2026-12-18"
stav: "Verified against official sources"
translationKey: "news.week-2026-12-18"
temata: [Home Assistant, News, Security, WLED, ESPHome, Shelly, UniFi]
obrazek: "/assets/images/novinky-2026-12-18.png"
obrazek_alt: "Illustration of a smart home receiving a security update beside an ESP development board and a colourful LED strip"
---
## Home Assistant 2026.12.2 fixes critical vulnerabilities

This roundup covers 11–17 December 2026 and follows the [last published edition](/news/2026-12-01-week-in-home-assistant/). There is a gap between the two articles because the next prepared roundup has not yet been published.

The week’s most important news is a security update. Home Assistant recommends moving to **Core 2026.12.2 or newer as soon as possible**. The release replaces `orjson`, a library in which researchers disclosed critical vulnerabilities. Home Assistant says it has found no evidence that they were exploited in any Home Assistant installation.

Home Assistant OS users can open the three-dot menu in Settings and check for updates. Container users need the 2026.12.2 image. As a precaution, Nabu Casa also disabled Home Assistant Link remote access for installations running 2026.12.1 or older; access returns after the update. This advice comes from the official alert, not from our own attack testing.

## WLED gains the protection of the Open Home Foundation

WLED creator Christian Schwinne has donated the project to the **Open Home Foundation**. The popular open-source software for addressable LED strips now has long-term organisational support and protection against being bought and closed by a company. Schwinne remains the project lead and development is expected to stay open.

Nothing changes in the way Home Assistant users connect WLED. The official integration continues to communicate locally and can control lights, segments, effects, palettes and saved presets. Joining the foundation is therefore not a new feature or firmware update. It is primarily news about the future of a project that many homes rely on for lighting.

## ESPHome 2026.12 brings a major foundation and a quick fix

ESPHome shipped stable **2026.12.0** on 16 December, followed by **2026.12.1** later the same day. The main release moves ESP32 to ESP-IDF 6, reduces the memory overhead of sensor states on ESP8266 and can embed a device’s source YAML in its firmware for later recovery. A new layered packet interface also lets devices exchange packets over UART, UDP or supported radios without Home Assistant acting as the middleman.

Maintenance release 2026.12.1 tightens protection against other websites reading an ESPHome camera stream, closes keyless API connections when the provisioning window ends and fixes several USB, Wi-Fi and Bluetooth issues. Before updating custom devices, read the upgrade notes and try one less important node first. These findings are based on release notes; we did not test the boards physically.

## What was not confirmed this week

Shelly still labels version 2.2.2 as an unreleased beta in its public changelog, so we do not treat its entries as stable firmware. Ubiquiti introduced UniFi Remote on 15 December, but the official sources do not show a related new feature in the Home Assistant integration. We also found no new stable Home Assistant OS release and no separate OpenAI or Gemini model announcement during the period.

## Sources

- [Home Assistant – critical security update 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update/)
- [Home Assistant Alerts – orjson alert](https://alerts.home-assistant.io/alerts/orjson/)
- [Home Assistant Core – full 2026.12 changelog](https://www.home-assistant.io/changelogs/core-2026.12/)
- [Open Home Foundation – securing WLED’s future](https://www.openhomefoundation.org/blog/2026/12/15/securing-a-bright-future-for-wled/)
- [Home Assistant – WLED integration](https://www.home-assistant.io/integrations/wled/)
- [ESPHome 2026.12 release overview](https://esphome.io/blog/2026/12/16/esphome-2026-12/)
- [ESPHome 2026.12.0 full changelog](https://esphome.io/changelog/2026.12.0/)
- [ESPHome 2026.12.1 on GitHub](https://github.com/esphome/esphome/releases/tag/2026.12.1)
- [Shelly – Gen2+ firmware changelog](https://shelly-api-docs.shelly.cloud/gen2/changelog/)
- [Ubiquiti – announcement overview](https://ui.com/whats-new)
- [Home Assistant OS releases](https://github.com/home-assistant/operating-system/releases)
