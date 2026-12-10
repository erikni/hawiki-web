---
title: "Music Assistant v Home Assistantu: hudba napříč službami a reproduktory"
seoTitle: "Music Assistant a Home Assistant: společná hudební knihovna"
integrationName: "Music Assistant"
description: "Spojte hudební služby, místní soubory a různé reproduktory přes lokální server Music Assistant a ovládejte je z Home Assistantu."
cas: "11 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/music-assistant-home-assistant.png"
obrazek_alt: "Hudební knihovna Music Assistant propojující různé zdroje a reproduktory v domácnosti"
temata: ["Music Assistant", "Hudba", "Reproduktory", "Lokální server", "Multiroom"]
related: ["integrace/sonos-home-assistant", "integrace/spotify-home-assistant", "integrace/piper-home-assistant"]
translationKey: "integrations.music-assistant-home-assistant"
---

Integrace **Music Assistant** připojí Home Assistant k serveru Music Assistant. Ten sjednotí místní soubory, internetová rádia a podporované streamovací služby do jedné knihovny a přehrává je na kompatibilních reproduktorech různých značek. Každý přehrávač se v Home Assistantu zobrazí jako entita `media_player`.

## Server, zdroje a přehrávače

Na Home Assistant OS může průvodce nainstalovat a spustit oficiální aplikaci Music Assistant. U jiné instalace musí server už běžet samostatně podle dokumentace projektu. V **Nastavení → Zařízení a služby** potvrďte nalezenou instanci, nebo zvolte **Přidat integraci → Music Assistant** a zadejte adresu serveru.

Po prvním otevření webového rozhraní Music Assistant přidejte poskytovatele hudby a přehrávačů. Každá streamovací služba může vyžadovat vlastní účet či předplatné. Dostupnost poskytovatele neznamená, že smíte obcházet jeho podmínky nebo ochranu obsahu.

Music Assistant udržuje frontu na domácím serveru, takže zavření telefonu či prohlížeče přehrávání nezastaví. Umí přesunout frontu mezi místnostmi a seskupovat kompatibilní přehrávače. Synchronizace ale závisí na protokolu a zařízení; ne každou kombinaci lze přehrávat přesně současně.

## Použití v Home Assistantu

- Na dashboard přidejte přehrávače pro místnosti a ovládejte přehrávání, hlasitost i aktuální skladbu.
- Automatizace může ráno spustit oblíbené rádio, ale přidejte podmínku přítomnosti a rozumný limit hlasitosti.
- Tlačítko oblíbené skladby umožní aktuální titul uložit bez hledání v aplikaci, pokud to zvolený poskytovatel podporuje.

Akce Music Assistantu se objeví až po správném propojení serveru. Při výběru v editoru automatizace hledejte akce integrace, ne pouze obecné akce přehrávače.

## Soukromí a řešení potíží

Knihovna a fronty běží doma; projekt uvádí, že nesbírá ani nesdílí historii přehrávání. Připojené online služby však zpracovávají vlastní streamy podle svých podmínek. Server nevystavujte přímo internetu a aktualizujte jeho aplikaci i Home Assistant.

Když přehrávač chybí, ověřte nejprve jeho poskytovatele v Music Assistantu a síťové objevování. Při výpadcích synchronizace zkuste stejný typ přehrávačů a zkontrolujte kvalitu Wi‑Fi. Chybějící akce obvykle znamenají nedokončené nastavení integrace nebo nutnost znovu načíst stránku.

## Zdroje

- [Home Assistant: integrace Music Assistant](https://www.home-assistant.io/integrations/music_assistant/)
- [Music Assistant: dokumentace projektu](https://www.music-assistant.io/)
