---
title: "Google Gemini v Home Assistantu: konverzace a hlas"
seoTitle: "Google Gemini v Home Assistantu: konverzace a hlas"
integrationName: "Google Gemini"
description: "Nastavení Gemini API, konverzačního agenta, STT/TTS, AI nástrojů, nákladů a soukromí."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/google-gemini-home-assistant.png"
obrazek_alt: "Google Gemini propojená s Home Assistantem"
temata: ["Google Gemini", "Home Assistant", "AI", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/ollama-home-assistant", "integrace/model-context-protocol-client-home-assistant"]
translationKey: "integrations.google-gemini-home-assistant"
---

Google Gemini přidává konverzačního agenta, převod řeči na text a textu na řeč. Potřebujete API klíč z Google AI Studio a služba musí být dostupná ve vašem regionu.

## Nastavení

V Google AI Studio vytvořte klíč, potom v Nastavení → Zařízení a služby přidejte Google Gemini. V možnostech agenta zvolte model, instrukce, limit odpovědi a AI tools. Doporučená nastavení jsou bezpečný začátek.

Device control vidí jen entity vystavené hlasovým asistentům. Sada Home Assistant má široká správcovská práva a není určena hlasovým satelitům. Začněte několika necitlivými zařízeními.

## Praktické použití a bezpečnost

Gemini lze použít pro přirozené otázky o domácnosti nebo pro AI úlohu nad obrázkem, pokud ji zvolený model a funkce podporují. Google Search nelze podle dokumentace přímo kombinovat s vybranými AI tools bez zvláštního postupu.

Bezplatný plán má limity a jeho data mohou být používána pro zlepšování produktů; placený plán se řídí aktuálním ceníkem. Při chybě ověřte klíč, region, kvótu, model a protokol Home Assistantu.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Google Gemini](https://www.home-assistant.io/integrations/google_generative_ai_conversation/)
- [Google AI: Gemini API documentation](https://ai.google.dev/gemini-api/docs)

