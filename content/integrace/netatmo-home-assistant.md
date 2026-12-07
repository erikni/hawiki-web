---
title: "Netatmo v Home Assistantu: nastavení a použití"
seoTitle: "Netatmo v Home Assistantu: nastavení a použití"
integrationName: "Netatmo"
description: "Netatmo propojuje meteorologické stanice, termostaty, ventily, kamery a zvonky podporované účtem Netatmo. Většina dat prochází cloudem; nabídka entit se liší podle produktu a země."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/netatmo-home-assistant.png"
obrazek_alt: "Netatmo propojená s Home Assistantem"
temata: ["Netatmo", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/matter-home-assistant", "integrace/mqtt-home-assistant", "integrace/home-assistant-cloud-home-assistant"]
translationKey: "integrations.netatmo-home-assistant"
---

Netatmo propojuje meteorologické stanice, termostaty, ventily, kamery a zvonky podporované účtem Netatmo. Většina dat prochází cloudem; nabídka entit se liší podle produktu a země.

## Nastavení a možnosti

Přidejte integraci a dokončete OAuth přihlášení k účtu Netatmo. Pokud používáte Home Assistant Cloud, může být nastavení webhooks jednodušší; vlastní vzdálená URL musí být bezpečná a správně dosažitelná.

Stanice poskytují teplotu, vlhkost, CO₂ a další měření, topení klimatické entity a kamery příslušné události. Přesné funkce ověřte u konkrétního výrobku.

## Použití, bezpečnost a potíže

Větrání lze doporučit při vysokém CO₂ a topení omezit při otevřeném okně. Kamerové události a přítomnost jsou citlivé údaje; omezte uživatele a chraňte cloudový účet.

Při chybě ověřte oficiální aplikaci, autorizaci, webhook, veřejnou HTTPS URL a stav cloudu. Po změně hesla či oprávnění integraci znovu autorizujte.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Netatmo](https://www.home-assistant.io/integrations/netatmo/)
- [Netatmo: developer documentation](https://dev.netatmo.com/apidocumentation)

