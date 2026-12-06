---
title: "Alexa Devices v Home Assistantu: reproduktory a senzory"
seoTitle: "Alexa Devices v Home Assistantu: reproduktory a senzory"
integrationName: "Alexa Devices"
description: "Oficiální integrace Alexa Devices přidává podporovaná zařízení Amazon Echo a Alexa z účtu Amazon. Jde o cloudové spojení odlišné od vystavení zařízení Home Assistantu do Alexa."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/alexa-devices-home-assistant.png"
obrazek_alt: "Alexa Devices propojená s Home Assistantem"
temata: ["Alexa Devices", "Home Assistant", "Integrace", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/mqtt-home-assistant", "integrace/matter-home-assistant"]
translationKey: "integrations.alexa-devices-home-assistant"
---

Oficiální integrace Alexa Devices přidává podporovaná zařízení Amazon Echo a Alexa z účtu Amazon. Jde o cloudové spojení odlišné od vystavení zařízení Home Assistantu do Alexa.

## Nastavení a možnosti

Přidejte Alexa Devices v Nastavení → Zařízení a služby a dokončete přihlášení Amazon. Dostupná zařízení a entity závisí na regionu účtu a modelu; po změně hesla může být nutná opětovná autorizace.

Integrace může zpřístupnit přehrávače a podporované senzory či ovládací prvky. Nezaměňujte ji s komunitní integrací Alexa Media Player a neslibujte funkce, které oficiální integrace neuvádí.

## Použití, soukromí a potíže

Prakticky lze zahrnout Echo do přehledu médií nebo automatizace s dostupným senzorem. Cloudová data a příkazy procházejí Amazonem; omezte účtu oprávnění a chraňte přihlášení.

Když zařízení chybí, ověřte region, oficiální aplikaci Alexa, podporovaný model a opětovné přihlášení. Výpadek internetu nebo služby Amazon zastaví aktualizace.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices/)
- [Amazon Alexa: privacy](https://www.amazon.com/alexaprivacy)

