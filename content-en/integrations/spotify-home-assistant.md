---
title: "Spotify in Home Assistant: OAuth, Connect, and automations"
seoTitle: "Spotify and Home Assistant: OAuth setup and playback"
integrationName: "Spotify"
description: "Set up Spotify OAuth, select Spotify Connect sources, play playlists, automate playback, and understand API limits."
cas: "15 minutes read"
obtiznost: "Intermediate"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/spotify-home-assistant.png"
obrazek_alt: "A music library connected through the cloud to Home Assistant and several playback devices"
temata: ["Spotify", "OAuth", "Spotify Connect", "Media", "Automation"]
related: ["integrations/sonos-home-assistant", "help/automation-not-working", "help/internet-outage"]
translationKey: "integrations.spotify-home-assistant"
---

The **Spotify** integration exposes an account as a `media_player`, lets you browse its library, and controls playback. It is cloud polling: Home Assistant uses the Spotify Web API and updates state at least every 30 seconds.

As of February 2026, Spotify requires Premium to create a Developer application. You also need a Spotify Connect playback device; the integration does not create an audio output.

## OAuth setup

1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/).
2. Set the exact Redirect URI to `https://my.home-assistant.io/redirect/oauth` and select **Web API**.
3. Save the Client ID and Client Secret securely.
4. Add **Spotify** under **Settings → Devices & services** and authorize the correct account.

If My Home Assistant is disabled, use `<HOME_ASSISTANT_URL>/auth/external/callback`; it must match the URL used during authentication. Never put the secret in YAML.

The API can start playback only on a source it already knows. Check `source_list` and manually start Spotify on the target if it is missing. Sonos is not supported as an output through the official Spotify API; use the Sonos integration or Music Assistant.

## Example 1: morning playlist

```yaml
alias: Spotify - morning playlist
triggers:
  - trigger: time
    at: "07:00:00"
conditions:
  - condition: state
    entity_id: person.jane
    state: "home"
actions:
  - action: media_player.select_source
    target:
      entity_id: media_player.spotify_jane
    data:
      source: "Living room"
  - action: media_player.play_media
    target:
      entity_id: media_player.spotify_jane
    data:
      media_content_id: "spotify:playlist:REPLACE_ID"
      media_content_type: "playlist"
mode: single
```

## Example 2: pause when leaving

```yaml
alias: Spotify - pause when leaving
triggers:
  - trigger: state
    entity_id: person.jane
    from: "home"
    to: "not_home"
conditions:
  - condition: state
    entity_id: media_player.spotify_jane
    state: "playing"
actions:
  - action: media_player.media_pause
    target:
      entity_id: media_player.spotify_jane
mode: single
```

## Troubleshooting

Check the exact redirect URI and application credentials for OAuth failures. If a source is absent, activate Spotify on that device and reload the integration. Playback requires Premium, a valid playlist URI, internet access, and an API-visible source. State changes can appear late because the integration polls the cloud.

## Sources

- [Home Assistant: Spotify integration](https://www.home-assistant.io/integrations/spotify/)
- [Spotify Web API](https://developer.spotify.com/documentation/web-api)
- [Spotify Connect Web API](https://developer.spotify.com/documentation/web-api/concepts/spotify-connect)
- [Home Assistant: Application Credentials](https://www.home-assistant.io/integrations/application_credentials/)
