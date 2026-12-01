---
title: "This week in Home Assistant: smarter blinds and ESPHome fixes"
description: "News for 24–30 November 2026: the Home Assistant 2026.12 beta, more accurate blind tilt, ESPHome 2026.11.1, and checked Shelly, UniFi and MCP changes."
cas: "4 minutes"
obtiznost: "Roundup"
kontrola_zdroju: "2026-12-01"
stav: "Verified against official sources"
translationKey: "news.week-2026-12-01"
temata: [Home Assistant, News, Beta, ESPHome, Shelly, UniFi, MCP]
obrazek: "/assets/images/novinky-2026-12-01.png"
obrazek_alt: "Illustration of a smart home with tilted blinds, a local controller and two development boards during an update"
---
## The December release enters beta

This roundup covers 24–30 November 2026 and follows the [last published edition](/news/2026-11-18-week-in-home-assistant/). Home Assistant did not ship a new stable release during this period, but opened the 2026.12 beta. It reached **2026.12.0b3** on 30 November. This is a test release ahead of the planned stable version, not a routine update for a household that values predictability.

One practical change describes how blind slats really tilt. Home Assistant previously treated 0 as closed and 100 as open in most cases. Blinds whose slats turn through 180 degrees can instead be closed at both ends of the scale and most open in the middle. Integrations will be able to report the open position, one or two closed positions and the end angles. Actions, scenes and, in later releases, the interface and voice assistants can then follow the actual mechanics of the blind. Nothing changes for an integration that does not provide the new information.

## UniFi, Shelly and MCP changes remain a preview

The beta groups UniFi Network firewall-policy entities under a separate child device for each policy, which should make the device list easier to understand. For Shelly, the beta updates `aioshelly`, improves the choice of network address used as the CoIoT peer and refreshes thermostat configuration after a mode or setpoint change. These changes belong to the Home Assistant 2026.12 beta and are not in the current stable release.

OAuth 2 connections to a Home Assistant MCP server gain PKCE and resource-indicator support. The change mainly makes the sign-in flow safer and more precise for MCP clients. We did not find a separate OpenAI or Gemini model update in the releases checked for this period.

## ESPHome 2026.11.1 fixes updates and voice

ESPHome shipped maintenance release **2026.11.1** on 25 November. An ESP8266 web OTA update is now rejected if bytes are lost during transfer, instead of writing an incomplete firmware image. On ESP32 with ESP-IDF, the watchdog allows more time for a TLS handshake, while ESP8266 keeps interrupts enabled when preferences are saved to flash. A voice-assistant fix properly finishes a response stopped before playback begins.

The release also addresses several `esp32_hosted` cases, including an SDIO stall with older coprocessor firmware. It is most relevant to users already on the November ESPHome series, particularly those using OTA, voice or a separate networking coprocessor. Read the 2026.11.0 upgrade notes first, because the main release also changed some configuration requirements and automation behaviour.

## What we did not verify as a stable release

The official sources checked for this period show no new stable Home Assistant Core or Home Assistant OS release and no newly announced Works with Home Assistant partner. Shelly 2.2.2 is still listed as an unreleased beta, so its entries are not treated here as stable firmware. These findings come from documentation and release notes; we did not test them on physical devices.

## Sources

- [Home Assistant Core 2026.12.0b3](https://github.com/home-assistant/core/releases/tag/2026.12.0b3)
- [Home Assistant Contributors – describing cover tilt position](https://contributors.home-assistant.io/blog/2026/11/25/cover-tilt-position/)
- [Home Assistant – release versions and channels](https://contributors.home-assistant.io/releases/reference/versions/)
- [ESPHome 2026.11 release notes and 2026.11.1 fixes](https://esphome.io/blog/2026/11/18/esphome-2026-11/)
- [ESPHome 2026.11.1 on GitHub](https://github.com/esphome/esphome/releases/tag/2026.11.1)
- [Shelly – Gen2+ firmware changelog](https://shelly-api-docs.shelly.cloud/gen2/changelog/)
- [Home Assistant – UniFi Network integration](https://www.home-assistant.io/integrations/unifi/)
- [Home Assistant – Works with Home Assistant announcements](https://www.home-assistant.io/blog/categories/works-with-home-assistant)
- [Home Assistant OS releases](https://github.com/home-assistant/operating-system/releases)
