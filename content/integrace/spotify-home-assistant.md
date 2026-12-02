---
title: "Spotify v Home Assistantu: OAuth, Connect a automatizace"
seoTitle: "Spotify a Home Assistant: nastavení OAuth a přehrávání"
integrationName: "Spotify"
description: "Praktický návod na integraci Spotify: vývojářská aplikace, OAuth, Spotify Connect, výběr zdroje, playlisty a omezení API."
cas: "15 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-01"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/spotify-home-assistant.png"
obrazek_alt: "Hudební knihovna propojená přes cloud s Home Assistantem a několika přehrávači"
temata: ["Spotify", "OAuth", "Spotify Connect", "Média", "Automatizace"]
related: ["integrace/sonos-home-assistant", "pomoc/automatizace-nefunguje", "pomoc/vypadek-internetu"]
translationKey: "integrations.spotify-home-assistant"
---

Integrace **Spotify** zpřístupní účet jako entitu `media_player`, dovolí procházet knihovnu a ovládat přehrávání. Jde o cloudovou integraci: Home Assistant komunikuje se Spotify Web API a stav kontroluje nejméně jednou za 30 sekund.

Od února 2026 vyžaduje Spotify pro vytvoření vývojářské aplikace účet Premium. Potřebujete také alespoň jedno zařízení podporující Spotify Connect. Integrace sama nevytvoří zvukový výstup.

## Vytvoření OAuth aplikace

1. Přihlaste se do [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/).
2. Vytvořte aplikaci a jako Redirect URI vložte přesně `https://my.home-assistant.io/redirect/oauth`.
3. Vyberte **Web API**, uložte aplikaci a otevřete její nastavení.
4. Zkopírujte Client ID a Client Secret do správce hesel.
5. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Spotify**.
6. Vložte aplikační údaje a schvalte přístup ke správnému účtu Spotify.

Pokud nepoužíváte My Home Assistant, může být redirect URI `<VAŠE_HA_URL>/auth/external/callback`; adresa musí odpovídat URL použité při přihlášení. Secret nikdy nevkládejte do YAML ani veřejného repozitáře.

Více účtů lze připojit přes jednu vývojářskou aplikaci, ale další uživatele musíte přidat v User Management aplikace Spotify. Při přidávání dalšího účtu se nejdřív odhlaste na webu Spotify.

## Spotify Connect a zdroje

Spotify přehrává na zdroji, který zná jeho API. Seznam najdete v atributu `source_list` entity Spotify. Zařízení se někdy objeví až poté, co na něm ručně spustíte Spotify. Oficiální API neumí zahájit přehrávání na neznámém nebo dlouho neaktivním zdroji.

Sonos je sice Spotify Connect zařízení, ale oficiální Spotify API jej pro tento postup nepodporuje. Pro Sonos použijte jeho integraci nebo Music Assistant.

## Příklad 1: ranní playlist

Nahraďte entitu, název zdroje a odkaz na playlist. Blok vložte do YAML editoru nové automatizace.

```yaml
alias: Spotify – ranní playlist
triggers:
  - trigger: time
    at: "07:00:00"
conditions:
  - condition: state
    entity_id: person.jana
    state: "home"
actions:
  - action: media_player.select_source
    target:
      entity_id: media_player.spotify_jana
    data:
      source: "Obývací pokoj"
  - action: media_player.play_media
    target:
      entity_id: media_player.spotify_jana
    data:
      media_content_id: "spotify:playlist:NAHRADTE_ID"
      media_content_type: "playlist"
mode: single
```

Název zdroje musí přesně odpovídat `source_list`. Playlist ID získáte volbou Sdílet ve Spotify.

## Příklad 2: pozastavení při odchodu

```yaml
alias: Spotify – pauza při odchodu
triggers:
  - trigger: state
    entity_id: person.jana
    from: "home"
    to: "not_home"
conditions:
  - condition: state
    entity_id: media_player.spotify_jana
    state: "playing"
actions:
  - action: media_player.media_pause
    target:
      entity_id: media_player.spotify_jana
mode: single
```

## Omezení a řešení potíží

- **Chyba OAuth:** zkontrolujte přesnou Redirect URI, Client ID a odstranění starých aplikačních údajů v Home Assistantu.
- **Zdroj chybí:** otevřete Spotify přímo na zařízení, spusťte přehrávání a obnovte integraci.
- **Stav má zpoždění:** cloudové polling má interval; rychlé změny se nemusí projevit okamžitě.
- **Přehrávání nezačne:** ověřte Premium účet, aktivní zdroj a platný URI playlistu.
- **Více účtů přihlásí stejnou osobu:** odhlaste Spotify v prohlížeči a zopakujte přidání.
- **Výpadek internetu:** ovládání přes integraci nefunguje, protože API je cloudové.

Integrace je vhodná pro jednoduché ovládání vlastního účtu a Spotify Connect. Pro sjednocení více hudebních služeb a přehrávačů zvažte Music Assistant.

## Zdroje

- [Home Assistant: integrace Spotify](https://www.home-assistant.io/integrations/spotify/)
- [Spotify for Developers: Web API](https://developer.spotify.com/documentation/web-api)
- [Spotify: Connect Web API](https://developer.spotify.com/documentation/web-api/concepts/spotify-connect)
- [Home Assistant: aplikační údaje OAuth](https://www.home-assistant.io/integrations/application_credentials/)
