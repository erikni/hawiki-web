---
title: "Philips Hue v Home Assistantu: místní světla, scény a tlačítka"
seoTitle: "Philips Hue v Home Assistantu: místní světla, scény a tlačítka"
integrationName: "Philips Hue"
description: "Integrace Philips Hue komunikuje místně s Hue Bridge a zpřístupňuje světla, místnosti, zóny, scény a podporované události tlačítek. Internet není nutný pro běžné místní ovládání."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/philips-hue-home-assistant.png"
obrazek_alt: "Philips Hue propojená s Home Assistantem"
temata: ["Philips Hue", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/mqtt-home-assistant", "integrace/matter-home-assistant"]
translationKey: "integrations.philips-hue-home-assistant"
---

Integrace Philips Hue komunikuje místně s Hue Bridge a zpřístupňuje světla, místnosti, zóny, scény a podporované události tlačítek. Internet není nutný pro běžné místní ovládání.

## Nastavení a možnosti

Připojte Bridge v2 nebo podporovaný novější bridge do sítě. V Nastavení potvrďte nalezený Philips Hue, stiskněte tlačítko na bridge a dokončete párování.

Scény se aktivují jako scény Home Assistantu. Tlačítka a senzory mohou poskytovat události či triggery zařízení. Dostupnost závisí na firmwaru a zařízení; starý kulatý Bridge v1 není vhodnou základnou.

## Použití, soukromí a potíže

Prakticky lze aktivovat scénu při západu slunce nebo používat Hue tlačítko pro více systémů. Home Assistant nezruší přímé fungování aplikace Hue. Bridge rezervujte na stálé IP a nevystavujte jej do internetu.

Při chybě ověřte síť, firmware a stisk párovacího tlačítka. Při výměně bridge přeneste zařízení podle postupu Signify a poté zkontrolujte entity a automatizace.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Philips Hue](https://www.home-assistant.io/integrations/hue/)
- [Philips Hue: support](https://www.philips-hue.com/en-us/support)

