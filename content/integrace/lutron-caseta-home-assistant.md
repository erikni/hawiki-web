---
title: "Lutron Caséta v Home Assistantu: světla, rolety a ovladače"
seoTitle: "Lutron Caséta a Home Assistant: místní ovládání osvětlení"
integrationName: "Lutron Caséta"
description: "Propojte Lutron Caséta a další podporované systémy přes místní bridge a ovládejte světla, rolety, ventilátory, scény i tlačítka."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/lutron-caseta-home-assistant.png"
obrazek_alt: "Chytré osvětlení a rolety Lutron ovládané místně z Home Assistantu"
temata: ["Lutron Caséta", "Osvětlení", "Rolety", "Lokální ovládání", "Pico"]
related: ["integrace/philips-hue-home-assistant", "integrace/matter-home-assistant", "integrace/zha-home-assistant"]
translationKey: "integrations.lutron-caseta-home-assistant"
---

Integrace **Lutron Caséta** propojí Home Assistant s místním bridgem Lutron. Vedle Caséta podporuje také RA2 Select, RadioRA 3, HomeWorks QSX a Athena. Starší HomeWorks QS podporovaný není. Výhodou je rychlé místní ovládání bez závislosti každého povelu na internetu.

## Co lze připojit

Podle systému se objeví stmívače a spínače jako světla, rolety jako kryty, ventilátory, scény, senzory obsazenosti a tlačítka Pico či nástěnných klávesnic jako události a spouštěče zařízení. Přesná nabídka závisí na bridgi a jeho konfiguraci; Home Assistant nevytvoří funkce, které v projektu Lutron nejsou naprogramované.

Nejprve dokončete nastavení v oficiální aplikaci nebo instalačním nástroji Lutron. Bridge připojte do sítě dostupné z Home Assistantu a nastavte mu rezervaci DHCP. Potom otevřete **Nastavení → Zařízení a služby** a potvrďte nalezenou integraci, případně zvolte **Přidat integraci → Lutron Caséta**. Průvodce vás provede párováním.

Pokročilé ruční nastavení používá certifikát a soukromý klíč uvedené v `configuration.yaml`. Volte je jen u instalací, které automatický průvodce nepodporuje; soubory s klíči nikdy neukládejte do veřejného repozitáře.

## Praktické scénáře

- Tlačítku Pico přiřaďte spouštěč „odchod“, který vypne vybraná světla a zatáhne rolety. Nejprve ověřte každou akci samostatně a ponechte fyzické ovládání funkční.
- Senzor obsazenosti může rozsvítit chodbu jen po setmění. Přidejte prodlevu vypnutí, aby krátká ztráta detekce nezhasla světlo okamžitě.

Scény vytvořené v systému Lutron lze používat vedle scén Home Assistantu. Pro základní osvětlení je praktičtější zachovat klíčovou logiku v Lutronu, aby tlačítka fungovala i při odstávce Home Assistantu.

## Bezpečnost a potíže

Bridge ani jeho integrační rozhraní nevystavujte přímo internetu. Oddělené VLAN musí povolit potřebnou místní komunikaci a objevování. Když bridge není nalezen, ověřte IP adresu, stav sítě a podporovaný model. Chybějící tlačítko nebo scéna se často řeší nejprve synchronizací či konfigurací projektu Lutron. Po změně projektu zkontrolujte entity a spouštěče dříve, než se na automatizaci znovu spolehnete.

## Zdroje

- [Home Assistant: integrace Lutron Caséta](https://www.home-assistant.io/integrations/lutron_caseta/)
- [Lutron: Caséta Wireless](https://www.casetawireless.com/us/en)
