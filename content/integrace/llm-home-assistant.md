---
title: "LLM v Home Assistantu: nástroje, oprávnění a bezpečnost"
seoTitle: "LLM v Home Assistantu: nástroje, oprávnění a bezpečnost"
integrationName: "LLM"
description: "Jak Home Assistant poskytuje AI nástroje konverzačním agentům a jak bezpečně oddělit běžné ovládání od správy systému."
cas: "10 minut čtení"
obtiznost: "Pokročilá"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/llm-home-assistant.png"
obrazek_alt: "LLM propojená s Home Assistantem"
temata: ["LLM", "Home Assistant", "AI", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/ollama-home-assistant", "integrace/model-context-protocol-client-home-assistant"]
translationKey: "integrations.llm-home-assistant"
---

Integrace LLM je interní součást Home Assistantu. Načítá se s výchozí konfigurací a s integracemi konverzačních agentů; nelze ji ručně přidat, odebrat ani samostatně nastavit.

## Nastavení

Sada Device control čte a ovládá pouze entity vystavené hlasovým asistentům a může ji používat běžný uživatel. Sada Home Assistant sahá do celé instalace, historie, protokolů a konfigurace a je dostupná jen správcům.

V nastavení konkrétního agenta otevřete AI tools a povolte jen potřebné sady. Pro běžný hlasový provoz vytvořte samostatného asistenta pouze s Device control; správního agenta používejte odděleně.

## Praktické použití a bezpečnost

Prakticky lze zjišťovat teplotu, ovládat světla nebo hledat příčinu nedostupné integrace. Model se může splést a Home Assistant před akcí nemusí žádat potvrzení, proto nevystavujte zámky, alarmy a kritická zařízení bez další ochrany.

Chyba Error preparing LLM API obvykle souvisí s agentem nebo nepodporovanou sadou nástrojů. Historie také nemusí být dostupná, pokud použitý nástroj či entita požadovaná data neposkytuje.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: LLM](https://www.home-assistant.io/integrations/llm/)
- [Home Assistant developers: LLM API](https://developers.home-assistant.io/docs/core/llm/)

