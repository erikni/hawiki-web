---
title: "Tado v Home Assistantu: nastavení a použití"
seoTitle: "Tado v Home Assistantu: nastavení a použití"
integrationName: "Tado"
description: "Integrace Tado připojuje zóny vytápění, termostaty a podporovaný ohřev vody přes cloud Tado. Stav a ovládání závisejí na účtu, modelu a službách v konkrétní domácnosti."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/tado-home-assistant.png"
obrazek_alt: "Tado propojená s Home Assistantem"
temata: ["Tado", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/matter-home-assistant", "integrace/mqtt-home-assistant", "integrace/home-assistant-cloud-home-assistant"]
translationKey: "integrations.tado-home-assistant"
---

Integrace Tado připojuje zóny vytápění, termostaty a podporovaný ohřev vody přes cloud Tado. Stav a ovládání závisejí na účtu, modelu a službách v konkrétní domácnosti.

## Nastavení a možnosti

Přidejte Tado v Nastavení → Zařízení a služby a dokončete aktuální přihlašovací postup. Home Assistant vytváří klimatické entity pro zóny a senzory teploty, vlhkosti či přítomnosti podle dostupnosti.

Změna teploty může vytvořit ruční překrytí plánu. Před automatizací ověřte dobu platnosti a chování návratu k rozvrhu. Polling a cloudové API mají limity, proto nevytvářejte zbytečně časté změny.

## Použití, bezpečnost a potíže

Prakticky lze snížit teplotu při otevřeném okně nebo přepnout režim přítomnosti. Auto‑Assist je placená funkce Tado a není automaticky nahrazena integrací Home Assistantu.

Při nedostupnosti ověřte aplikaci, účet, cloud a opětovné přihlášení. Neovládejte kotel rychlým střídáním hodnot; zachovejte bezpečnostní logiku topného systému.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Tado](https://www.home-assistant.io/integrations/tado/)
- [Tado: support](https://support.tado.com/)

