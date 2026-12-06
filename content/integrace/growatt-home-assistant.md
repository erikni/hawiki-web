---
title: "Growatt v Home Assistantu: fotovoltaika přes cloud"
seoTitle: "Growatt a Home Assistant: výroba, baterie a Energy"
integrationName: "Growatt"
description: "Připojení účtu Growatt, přehled výroby a baterie, nastavení Energy dashboardu a bezpečné automatizace."
cas: "10 minut čtení"
obtiznost: "Snadná"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/growatt-home-assistant.png"
obrazek_alt: "Solární panely, střídač a baterie připojené přes cloud k Home Assistantu"
temata: ["Growatt", "Fotovoltaika", "Baterie", "Energy dashboard", "Cloud"]
related: ["integrace/goodwe-inverter-home-assistant", "integrace/solax-power-home-assistant", "integrace/solaredge-home-assistant"]
translationKey: "integrations.growatt-home-assistant"
---

Integrace **Growatt** přenáší do Home Assistantu údaje z účtu Growatt. Jde o cloudové spojení: Home Assistant nečte střídač přímo v domácí síti a bez internetu se hodnoty neobnovují. Podporované senzory se liší podle typu střídače, elektrárny, baterie a způsobu přihlášení.

## Co si připravit

Potřebujete funkční účet Growatt a elektrárnu, kterou vidíte v aplikaci ShinePhone nebo webovém portálu. Home Assistant nabízí přihlášení uživatelským jménem a heslem nebo API tokenem. Pokud je token pro váš účet dostupný, dejte mu přednost. V portálu jej najdete v nastavení účtu pod položkou API Key. Některé modely však tokenové rozhraní nepodporují; v takovém případě použijte běžné přihlášení.

Při přidání zvolte správný regionální server. Chybný region je častým důvodem, proč se přihlášení nezdaří nebo se nezobrazí žádná elektrárna.

## Přidání a Energy dashboard

1. Otevřete **Nastavení → Zařízení a služby → Přidat integraci → Growatt**.
2. Zvolte způsob přihlášení, region a účet nebo elektrárnu.
3. Po dokončení otevřete zařízení a několik hodin kontrolujte dostupnost a jednotky senzorů.

Do Energy dashboardu vybírejte kumulativní energii v kWh, například celkovou výrobu, odběr a dodávku do sítě nebo nabití a vybití baterie. Okamžitý výkon ve W patří do běžné karty, ne do polí pro denní či celkovou energii. Názvy a znaménka vždy ověřte proti portálu Growatt.

Praktická automatizace může upozornit na dlouhodobý výpadek výroby během dne nebo spustit pružnou spotřebu při stabilním přebytku. Použijte zpoždění a rezervu, aby krátké změny oblačnosti nespínaly zařízení příliš často. Dostupné ovládací prvky se liší podle zařízení; před změnou režimu střídače si ověřte význam hodnot v dokumentaci konkrétního modelu.

## Soukromí a řešení potíží

Přístupové údaje nebo token dávají Home Assistantu přístup k energetickým datům účtu. Chraňte zálohy, používejte unikátní heslo a token při podezření zneplatněte. Integrace využívající přihlášení ShinePhone může narazit na omezení počtu požadavků, proto nevytvářejte další nástroje, které účet zbytečně dotazují.

Když data chybějí, ověřte region, oprávnění účtu a to, zda je elektrárna dostupná v oficiální aplikaci. Nulové hodnoty v noci jsou normální; dlouhé výpadky přes den porovnejte s portálem Growatt. Tento návod vychází z dokumentace, nikoli z testu na konkrétním střídači.

## Zdroje

- [Home Assistant: integrace Growatt](https://www.home-assistant.io/integrations/growatt_server/)
- [Growatt: OpenAPI](https://www.growatt.com/support/openapi)
