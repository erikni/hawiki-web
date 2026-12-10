---
title: "Music Assistant in Home Assistant: music across services and speakers"
seoTitle: "Music Assistant and Home Assistant: one music library"
integrationName: "Music Assistant"
description: "Unify music services, local files and different speakers through a local Music Assistant server and control them from Home Assistant."
cas: "11 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/music-assistant-home-assistant.png"
obrazek_alt: "A Music Assistant library connecting different music sources and home speakers"
temata: ["Music Assistant", "Music", "Speakers", "Local server", "Multiroom"]
related: ["integrations/sonos-home-assistant", "integrations/spotify-home-assistant", "integrations/piper-home-assistant"]
translationKey: "integrations.music-assistant-home-assistant"
---

The **Music Assistant** integration connects Home Assistant to a Music Assistant server. It combines local files, internet radio and supported streaming services into one library and plays them on compatible speakers from different brands. Each player appears in Home Assistant as a `media_player` entity.

## Server, sources and players

On Home Assistant OS, the setup flow can install and start the official Music Assistant app. Other installation types need an existing server following the project documentation. Confirm the discovered instance under **Settings → Devices & services**, or select **Add integration → Music Assistant** and enter the server address.

Open the Music Assistant interface and add music and player providers. Streaming services can require their own accounts or subscriptions. Provider support does not bypass a service’s terms or content protection.

The playback queue lives on the home server, so closing a phone or browser does not stop it. Music Assistant can transfer a queue and group compatible players. Synchronization depends on protocols and hardware; not every combination plays in exact sync.

## Home Assistant uses

- Add room players to a dashboard for playback, volume and now-playing information.
- Start a morning radio station only when someone is home, with a safe volume limit.
- Save the current track as a favorite when the chosen provider supports that feature.

Music Assistant-specific actions appear only after the server is correctly linked. Look for its integration actions in the automation editor, not just generic media-player actions.

## Privacy and troubleshooting

The library and queues run at home; the project says it does not collect or share listening history. Connected online services still process their streams under their own privacy terms. Do not expose the server directly to the internet, and keep both components updated.

For a missing player, check its provider inside Music Assistant and local discovery. For synchronization problems, test similar player types and Wi-Fi quality. Missing actions usually indicate incomplete integration setup or a page that needs reloading.

## Sources

- [Home Assistant: Music Assistant integration](https://www.home-assistant.io/integrations/music_assistant/)
- [Music Assistant project documentation](https://www.music-assistant.io/)
