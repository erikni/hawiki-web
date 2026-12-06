---
title: "Dacia v Home Assistantu: stav vozu přes účet My Dacia"
seoTitle: "Dacia a Home Assistant: baterie, dojezd a nabíjení"
integrationName: "Dacia"
description: "Jak přidat vůz Dacia přes integraci Renault a bezpečně využít dostupný stav baterie, dojezd či nabíjení."
cas: "9 minut čtení"
obtiznost: "Snadná"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/dacia-home-assistant.png"
obrazek_alt: "Elektrický vůz před domem s přehledem nabíjení v Home Assistantu"
temata: ["Dacia", "Automobil", "Elektromobil", "Nabíjení", "Cloud"]
related: ["integrace/skoda-home-assistant", "integrace/tesla-fleet-home-assistant", "integrace/tesla-wall-connector-home-assistant"]
translationKey: "integrations.dacia-home-assistant"
---

Integrace **Dacia** je v Home Assistantu virtuální integrace poskytovaná integrací Renault. Po zvolení Dacia se proto nastavení i entity řídí dokumentací Renault. Připojení používá cloudový účet a dostupné údaje závisejí na modelu, výbavě, zemi a službách aktivních v aplikaci My Dacia.

## Přidání vozu

Nejdřív ověřte, že se vůz a jeho aktuální údaje zobrazují v oficiální aplikaci My Dacia. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Dacia**, přihlaste se stejným účtem a zvolte region. Po načtení vozu zkontrolujte skutečně vytvořené entity; nelze předpokládat, že každý model nabídne stav trakční baterie, dojezd, polohu nebo ovládací prvky.

U elektromobilu lze stav nabití a dojezd zobrazit na přehledu a připravit upozornění na nízkou baterii. Pokud se objeví stav nabíjení, může automatizace oznámit jeho přerušení. Příkazy ovlivňující vozidlo používejte opatrně, s jasnými podmínkami a až po ručním vyzkoušení.

## Soukromí a řešení potíží

Cloudový účet může obsahovat citlivá data o vozidle a cestách. Chraňte heslo i zálohy Home Assistantu, používejte vícefaktorové ověření, pokud je dostupné, a omezte přístup dalších uživatelů k entitám vozu. Obnovování není okamžité a integrace nenahrazuje bezpečnostní ani diagnostické systémy auta.

Když se vůz nepřidá, ověřte My Dacia, region účtu a platnost připojených služeb. Dočasný výpadek cloudu může způsobit nedostupné nebo starší hodnoty. Tento článek popisuje dokumentované možnosti a nebyl testován na konkrétním voze.

## Zdroje

- [Home Assistant: Dacia](https://www.home-assistant.io/integrations/dacia/)
- [Home Assistant: Renault](https://www.home-assistant.io/integrations/renault/)
- [Dacia: My Dacia](https://www.dacia.cz/my-dacia.html)
