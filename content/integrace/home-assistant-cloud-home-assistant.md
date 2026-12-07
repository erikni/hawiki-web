---
title: "Home Assistant Cloud (Link): vzdálený přístup a hlas"
seoTitle: "Home Assistant Cloud (Link): vzdálený přístup a hlas"
integrationName: "Home Assistant Cloud"
description: "Předplatné Nabu Casa pro bezpečný vzdálený přístup, Alexa, Google Home, hlasové služby a zálohy."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/home-assistant-cloud-home-assistant.png"
obrazek_alt: "Home Assistant Cloud propojená s Home Assistantem"
temata: ["Home Assistant Cloud", "Home Assistant", "Cloud", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/ollama-home-assistant", "integrace/model-context-protocol-client-home-assistant"]
translationKey: "integrations.home-assistant-cloud-home-assistant"
---

Služba známá jako Home Assistant Cloud se v aktuální dokumentaci označuje Home Assistant Link. Propojuje místní Home Assistant s bezpečným vzdáleným přístupem, Alexa a Google Home, cloudovým STT/TTS, webhooks a externím úložištěm záloh.

## Nastavení

Integrace je součástí default_config. V Nastavení otevřete Home Assistant Link, vytvořte účet Nabu Casa, přihlaste se a aktivujte zkušební období nebo předplatné. Aktuální cenu vždy ověřte na webu Nabu Casa.

Vzdálená URL nevyžaduje ruční přesměrování portu. Přesto chraňte účet silným heslem a vícefaktorovým ověřením. U Alexa a Google Home vystavte jen zařízení, která chcete ovládat hlasem.

## Praktické použití a bezpečnost

Praktický scénář je vzdálené upozornění a přístup bez vlastní VPN. Druhý je cloudová hlasová pipeline pro slabší hardware. Akce cloud.remote_connect a cloud.remote_disconnect dovolují vzdálený přístup zapínat a vypínat automatizací.

Když spojení nefunguje, ověřte stav předplatného, internet, čas systému a přihlášení. Výpadek cloudu neblokuje místní automatizace, ale vzdálený přístup a cloudové služby mohou být nedostupné.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Home Assistant Link](https://www.home-assistant.io/integrations/cloud/)
- [Nabu Casa: Home Assistant Cloud](https://www.nabucasa.com/)

