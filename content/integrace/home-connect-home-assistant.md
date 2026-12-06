---
title: "Home Connect v Home Assistantu: spotřebiče Bosch a Siemens"
seoTitle: "Home Connect v Home Assistantu: spotřebiče Bosch a Siemens"
integrationName: "Home Connect"
description: "Home Connect propojuje podporované domácí spotřebiče značek skupiny BSH přes cloud. Dostupné senzory a akce závisí na typu spotřebiče, modelu, zemi a bezpečnostních omezeních výrobce."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/home-connect-home-assistant.png"
obrazek_alt: "Home Connect propojená s Home Assistantem"
temata: ["Home Connect", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/mqtt-home-assistant", "integrace/matter-home-assistant"]
translationKey: "integrations.home-connect-home-assistant"
---

Home Connect propojuje podporované domácí spotřebiče značek skupiny BSH přes cloud. Dostupné senzory a akce závisí na typu spotřebiče, modelu, zemi a bezpečnostních omezeních výrobce.

## Nastavení a možnosti

Nejdřív přidejte spotřebič do oficiální aplikace Home Connect. V Home Assistantu přidejte integraci a dokončete OAuth přihlášení; heslo se nezadává přímo do Home Assistantu.

Zobrazit lze stav programu, dveří, zbývající čas a další hodnoty. Některé programy lze spustit jen tehdy, když je na spotřebiči aktivní vzdálené ovládání; bezpečnostní blokace nelze obejít.

## Použití, soukromí a potíže

Praktická automatizace oznámí dokončení myčky nebo upozorní na otevřenou lednici. Vzdálené spuštění trouby či jiného rizikového spotřebiče používejte jen podle pokynů výrobce a s vědomím osoby doma.

Když akce selže, zkontrolujte aplikaci, remote start, zavřené dveře, zvolený program a cloud. Po změně účtu integraci znovu autorizujte.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Home Connect](https://www.home-assistant.io/integrations/home_connect/)
- [Home Connect: developer documentation](https://api-docs.home-connect.com/)

