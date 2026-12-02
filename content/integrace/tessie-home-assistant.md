---
title: "Tessie v Home Assistantu: Tesla bez vlastního Fleet API"
seoTitle: "Tessie a Home Assistant: Tesla, nabíjení a automatizace"
integrationName: "Tessie"
description: "Praktický návod na Tessie: připojení Tesly a Powerwallu, API token, virtuální klíč, nabíjení, klimatizace a automatizace."
cas: "18 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-02"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/tessie-home-assistant.png"
obrazek_alt: "Elektromobil a domácí baterie propojené přes zabezpečenou cloudovou službu s Home Assistantem"
temata: ["Tessie", "Tesla", "Elektromobil", "Nabíjení", "Automatizace"]
related: ["integrace/tesla-fleet-home-assistant", "navody/tesla-teslamate", "integrace/spotify-home-assistant"]
translationKey: "integrations.tessie-home-assistant"
---

Integrace **Tessie** propojí Home Assistant s vozidly Tesla a energetickými produkty přidanými k placenému účtu Tessie. Je vhodná pro uživatele, kteří chtějí rychlé nastavení, bohatý výběr entit a ovládání bez zakládání vlastní aplikace Tesla Fleet API.

Home Assistant nekomunikuje s autem přímo. Požadavky jdou přes cloud Tessie a následně do služeb Tesla. Tessie tak může zpracovávat citlivá data, například přesnou polohu, historii jízd, stav zámků a příkazy vozidla. Přístupový token proto chraňte jako heslo.

## Co potřebujete

- aktivní předplatné Tessie a připojený účet Tesla;
- přístupový token vytvořený v nastavení Tessie;
- u většiny novějších vozidel také Tesla Virtual Key pro podepisování příkazů;
- trvalé internetové připojení Home Assistantu, Tessie i vozidla.

Integrace podporuje Model 3, Y, S, X a Cybertruck. Z energetických produktů dokumentace uvádí Powerwall 2/3, Powerwall+ a solární střídače. Dostupné entity se liší podle modelu, výbavy, firmwaru, oprávnění účtu a předplatného Tessie.

## Instalace krok za krokem

1. Přihlaste se do Tessie a připojte svůj účet Tesla.
2. V nastavení pro vývojáře vytvořte nový přístupový token a bezpečně jej uložte.
3. Pokud aplikace Tessie vyžádá virtuální klíč, dokončete jeho instalaci přes aplikaci Tesla. Klíč umožňuje kryptograficky podepisovat příkazy.
4. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Tessie**.
5. Vložte token a dokončete průvodce. Vozidla a energetické produkty se přidají automaticky.

Token nevkládejte do automatizací, screenshotů ani veřejného repozitáře. Pokud jej zveřejníte, zrušte jej v Tessie a vytvořte nový. Změnu tokenu nelze podle aktuální dokumentace provést rekonfigurací; integraci je nutné odstranit a přidat znovu.

## Co integrace zpřístupní

U vozidla lze sledovat baterii, dojezd, nabíjení, polohu, teploty, pneumatiky, dveře a okna. Podporované příkazy zahrnují klimatizaci, zámky, kufr a frunk, nabíjecí port, limit a proud nabíjení, Sentry Mode nebo navigační cíl. Ne každé vozidlo nabízí všechny funkce.

U Powerwallu a solárního systému jsou dostupné okamžité výkony, stav baterie, spotřeba domu, import a export sítě i kumulativní energie pro energetický panel. Některé diagnostické entity jsou ve výchozím stavu vypnuté.

Data vozidla se podle dokumentace načítají z cache Tessie přibližně každých 10 sekund. Energetická data mají jiné intervaly. Časté příkazy mohou auto probouzet a zvyšovat jeho klidovou spotřebu.

## Datový tok a oprávnění

Tessie ukládá a zprostředkovává data získaná od Tesla Fleet API. Home Assistant se autentizuje tokenem Tessie, nikoli heslem k účtu Tesla. Výhoda je jednodušší konfigurace a rychlá cache; nevýhoda je další poskytovatel, kterému svěřujete data vozu. Do automatizací proto nezapisujte VIN, token ani přesnou polohu, pokud je nepotřebujete.

Oprávnění jsou rozdělena podle typu operace. Vehicle Information stačí pro základní stav, Vehicle Location pro polohu, Vehicle Commands pro klimatizaci či zámky a Vehicle Charging Management pro nabíjení. Energetické produkty mají vlastní rozsahy. Když integrace některá data zobrazuje, ale příkaz selhává, často chybí právě příkazový rozsah nebo virtuální klíč.

Virtuální klíč není běžný API token. Tessie pomocí svého privátního klíče podepíše příkaz a vozidlo ověří odpovídající klíč, který jste mu předem povolili. Podle aktuální dokumentace je podepisování relevantní pro všechny Model 3/Y a Model S/X od roku 2021. Odebráním virtuálního klíče v Tesle můžete příkazový přístup Tessie zrušit.

## Jak pracovat s entitami

Nejdřív si v **Nastavení → Zařízení a služby → Tessie** otevřete stránku vozidla a projděte skutečné entity. Identifikátory v příkladech jsou pouze vzory. Zvlášť zkontrolujte:

- zda `binary_sensor` nabíjení používá hodnoty `on` a `off`;
- který `switch` spouští nabíjení a který ovládá Sentry Mode;
- zda je klimatizace dostupná jako `climate` a podporuje cílovou teplotu;
- které diagnostické senzory jsou ve výchozím stavu vypnuté;
- zda máte u více vozů jasné a stabilní názvy zařízení.

U bezpečnostně citlivých funkcí, jako je odemknutí, otevření kufru nebo bezklíčové řízení, nepoužívejte automatizaci založenou jen na jedné snadno napodobitelné podmínce. Pro běžnou domácnost jsou bezpečnější automatizace klimatizace, nabíjení a notifikací.

## Příklad 1: předehřátí před odjezdem

Vytvořte novou automatizaci, otevřete její YAML editor a nahraďte entitu klimatizace.

```yaml
alias: Tessie – předehřátí před cestou
triggers:
  - trigger: time
    at: "07:45:00"
conditions:
  - condition: time
    weekday: [mon, tue, wed, thu, fri]
actions:
  - action: climate.turn_on
    target:
      entity_id: climate.moje_tesla
    data:
      temperature: 21
mode: single
```

Příkaz se odešle jen ve všední dny. Před pravidelným používáním ověřte, že zvolená entita a cílová teplota fungují pro váš model.

## Příklad 2: nabíjení v levném tarifu

Nahraďte senzor baterie, binární senzor nabíjení a přepínač nabíjení skutečnými ID entit.

```yaml
alias: Tessie – nabíjení v levném tarifu
triggers:
  - trigger: time
    at: "23:00:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.moje_tesla_battery_level
    below: 80
  - condition: state
    entity_id: binary_sensor.moje_tesla_battery_charging
    state: "off"
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.moje_tesla_charge
mode: single
```

Automatizace neověřuje, zda je kabel skutečně připojený. Neúspěšný příkaz proto není důkazem poruchy integrace.

## Potíže a omezení

- **Příkaz selže:** zkuste stejnou akci v aplikaci Tessie. Ta obvykle ukáže chybějící oprávnění nebo virtuální klíč.
- **Data se nemění:** zkontrolujte připojení účtu, rozsahy oprávnění a nastavení polí v Tessie. Některá pole se aktualizují podle tarifu.
- **Chybí poloha nebo ovládání:** při opětovné autorizaci povolte Vehicle Location, Vehicle Commands nebo Vehicle Charging Management podle potřeby.
- **Auto se často probouzí:** omezte automatizace a ruční aktualizace. Každé probuzení spotřebovává energii.
- **Diagnostika obsahuje citlivá data:** stažený diagnostický soubor může obsahovat kompletní odpověď API. Před sdílením jej zkontrolujte.

Tessie nabízí nejjednodušší cestu k širokému ovládání, ale přidává další placenou cloudovou službu. Pokud chcete přímé spojení přes oficiální API Tesla a nevadí vám složitější registrace, zvažte Tesla Fleet. Pro dlouhodobé statistiky jízd a nabíjení je alternativou TeslaMate.

Při výběru zvažte i cíl. Tessie je vhodná, když chcete ovládat auto a Powerwall z jednoho místa a nechcete spravovat Tesla Developer Application. Tesla Fleet dává větší kontrolu nad vlastními klíči a rozsahem oprávnění, ale vyžaduje doménu a sledování účtování. TeslaMate ukládá historii lokálně, avšak sám nenahrazuje plnohodnotné oficiální ovládání.

## Zdroje

- [Home Assistant: integrace Tessie](https://www.home-assistant.io/integrations/tessie/)
- [Tessie: Developer API](https://help.tessie.com/article/65-developer-api)
- [Tesla: Fleet API](https://developer.tesla.com/docs/fleet-api/)

