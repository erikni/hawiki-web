---
title: "IKEA TRÅDFRI v Home Assistantu: světla přes bránu"
seoTitle: "IKEA TRÅDFRI v Home Assistantu: světla přes bránu"
integrationName: "IKEA TRÅDFRI"
description: "Integrace připojuje starší bránu TRÅDFRI po místní síti. Home Assistant komunikuje s bránou lokálně; účet ani cloud nejsou potřeba pro běžné ovládání."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/ikea-tradfri-home-assistant.png"
obrazek_alt: "IKEA TRÅDFRI propojená s Home Assistantem"
temata: ["IKEA TRÅDFRI", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/mqtt-home-assistant", "integrace/matter-home-assistant"]
translationKey: "integrations.ikea-tradfri-home-assistant"
---

Integrace připojuje starší bránu TRÅDFRI po místní síti. Home Assistant komunikuje s bránou lokálně; účet ani cloud nejsou potřeba pro běžné ovládání.

## Nastavení a možnosti

Bránu připojte k síti, v routeru jí rezervujte adresu a připravte bezpečnostní kód ze štítku. Potom potvrďte nalezenou integraci nebo ji přidejte ručně a kód zadejte.

Podporována jsou hlavně světla a zásuvky. Ovladače a některé senzory mohou být v systému TRÅDFRI použity pro přímé vazby, ale nemusí se objevit jako plnohodnotné entity.

## Použití, soukromí a potíže

Prakticky lze vytvořit večerní scénu nebo vypnout všechna světla při odchodu. Bránu nevystavujte do internetu a chraňte kód. DIRIGERA se připojuje jinou cestou, například HomeKit Device nebo Matter.

Při nedostupnosti ověřte IP adresu, napájení brány a stejnou síť. Po resetu je nutné nové párování. U nové instalace zvažte DIRIGERA, ZHA nebo Zigbee2MQTT podle požadované správy.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: IKEA TRÅDFRI](https://www.home-assistant.io/integrations/tradfri/)
- [IKEA: smart lighting support](https://www.ikea.com/us/en/customer-service/product-support/smart-lighting/)

