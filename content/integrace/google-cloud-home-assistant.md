---
title: "Google Cloud v Home Assistantu: STT a TTS"
seoTitle: "Google Cloud v Home Assistantu: STT a TTS"
integrationName: "Google Cloud"
description: "Připojení Google Cloud Speech přes účet služby, nastavení hlasu, fakturace a ochrana přihlašovacího JSON souboru."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/google-cloud-home-assistant.png"
obrazek_alt: "Google Cloud propojená s Home Assistantem"
temata: ["Google Cloud", "Home Assistant", "Cloud", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/ollama-home-assistant", "integrace/model-context-protocol-client-home-assistant"]
translationKey: "integrations.google-cloud-home-assistant"
---

Integrace Google Cloud poskytuje cloudový převod řeči na text a textu na řeč pro pipeline Assist. Vyžaduje projekt Google Cloud, aktivní fakturaci, povolené Speech API a JSON klíč účtu služby.

## Nastavení

V Google Cloud vytvořte projekt, zapněte potřebné Text-to-Speech nebo Speech-to-Text API a vytvořte service account. Stáhněte JSON klíč a nahrajte jej při přidání integrace v Nastavení → Zařízení a služby.

U TTS vyberte jazyk, hlas, rychlost, výšku a formát. U STT nastavte jazyk a podporované parametry podle dokumentace. Chirp 3 HD může streamovat odpověď po větách a zkrátit čekání.

## Praktické použití a bezpečnost

Prakticky lze číst upozornění na reproduktoru nebo použít cloudové rozpoznávání v hlasové pipeline. Text i zvuk odcházejí do Google Cloud a použití se účtuje podle aktuálního ceníku.

JSON klíč je tajný přístupový údaj: neposílejte jej e-mailem ani do repozitáře a při úniku jej zrušte. Při potížích ověřte povolené API, fakturaci, oprávnění, kvóty, jazyk a dostupnost internetu.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Google Cloud](https://www.home-assistant.io/integrations/google_cloud/)
- [Google Cloud: Speech documentation](https://cloud.google.com/speech-to-text/docs)

