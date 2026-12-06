---
title: "Google Translate TTS v Home Assistantu: jednoduchá oznámení"
seoTitle: "Google Translate TTS v Home Assistantu: jednoduchá oznámení"
integrationName: "Google Translate text-to-speech"
description: "Integrace převádí text na řeč pomocí online služby Google Translate. Nevyžaduje vlastní API klíč, ale potřebuje internet a není určena jako garantovaná placená cloudová služba."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/google-translate-tts-home-assistant.png"
obrazek_alt: "Google Translate text-to-speech propojená s Home Assistantem"
temata: ["Google Translate text-to-speech", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/mqtt-home-assistant", "integrace/matter-home-assistant"]
translationKey: "integrations.google-translate-tts-home-assistant"
---

Integrace převádí text na řeč pomocí online služby Google Translate. Nevyžaduje vlastní API klíč, ale potřebuje internet a není určena jako garantovaná placená cloudová služba.

## Nastavení a možnosti

Přidejte ji v Nastavení → Zařízení a služby a zvolte výchozí jazyk. V pipeline Assist nebo akci tts.speak vyberte vzniklou TTS entitu a cílový přehrávač.

Podporované jazyky a chování hlasů se mohou měnit. Home Assistant může vytvořený zvuk ukládat do mezipaměti; přehrávač musí dosáhnout na URL média z Home Assistantu.

## Použití, soukromí a potíže

Použijte ji pro krátké oznámení otevřených dveří nebo dokončeného praní. Text odchází do služby Google, proto neposílejte citlivé údaje ani osobní zprávy.

Při tichu ověřte internet, jazyk, hlasitost a dostupnost mediální URL z přehrávače. Pro lokální provoz zvažte Piper, pro smluvní cloudovou službu Google Cloud TTS.

+
Krátkou zkušební větu přehrajte před vytvořením první automatizace.

## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Google Translate TTS](https://www.home-assistant.io/integrations/google_translate/)
- [Google: Translate](https://translate.google.com/)

