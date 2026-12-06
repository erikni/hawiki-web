---
title: "Nuki Bridge v Home Assistantu: nastavení a použití"
seoTitle: "Nuki Bridge v Home Assistantu: nastavení a použití"
integrationName: "Nuki Bridge"
description: "Integrace Nuki Bridge používá místní HTTP API bridge pro podporované zámky a opener. Příkazy z Home Assistantu zůstávají v místní síti, i když ekosystém Nuki může využívat také cloud."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/nuki-bridge-home-assistant.png"
obrazek_alt: "Nuki Bridge propojená s Home Assistantem"
temata: ["Nuki Bridge", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/matter-home-assistant", "integrace/mqtt-home-assistant", "integrace/home-assistant-cloud-home-assistant"]
translationKey: "integrations.nuki-bridge-home-assistant"
---

Integrace Nuki Bridge používá místní HTTP API bridge pro podporované zámky a opener. Příkazy z Home Assistantu zůstávají v místní síti, i když ekosystém Nuki může využívat také cloud.

## Nastavení a možnosti

V aplikaci Nuki zapněte HTTP API bridge a získejte token. Potom přidejte Nuki v Home Assistantu, zadejte adresu bridge a token. Adresu rezervujte v routeru.

Zámek poskytuje stav, baterii a podporované akce zamknutí či odemknutí; Opener má vlastní režimy. Události a dostupné entity závisejí na modelu a firmwaru. Token umožňuje citlivé příkazy, proto jej nesdílejte.

## Použití, bezpečnost a potíže

Praktická automatizace upozorní na nízkou baterii nebo nezamčené dveře po odchodu. Automatické odemykání stavte na více podmínkách a nikdy pouze na snadno podvrhnutelném údaji přítomnosti.

Při chybě ověřte dosah Bluetooth mezi bridge a zámkem, IP, HTTP API, token a firmware. Novější zařízení mohou nabídnout HomeKit nebo Matter; před volbou porovnejte lokální funkce.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Nuki Bridge](https://www.home-assistant.io/integrations/nuki/)
- [Nuki: Bridge HTTP API](https://developer.nuki.io/page/nuki-bridge-http-api-1-13/4/)

