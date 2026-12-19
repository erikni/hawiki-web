---
title: "HomeKit Device v Home Assistantu: nastavení a použití"
seoTitle: "HomeKit Device v Home Assistantu: nastavení a použití"
integrationName: "HomeKit Device"
description: "HomeKit Device přidává do Home Assistantu zařízení určená pro Apple HomeKit. Je opakem HomeKit Bridge: zařízení přijímá Home Assistant, místo aby Home Assistant vystavoval entity do Apple Domácnosti."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/homekit-device-home-assistant.png"
obrazek_alt: "HomeKit Device propojená s Home Assistantem"
temata: ["HomeKit Device", "Home Assistant", "Integrace", "Soukromí", "Bluetooth", "Thread"]
related: ["integrace/matter-home-assistant", "integrace/mqtt-home-assistant", "integrace/home-assistant-cloud-home-assistant"]
translationKey: "integrations.homekit-device-home-assistant"
---

HomeKit Device přidává do Home Assistantu zařízení určená pro Apple HomeKit. Je opakem HomeKit Bridge: zařízení přijímá Home Assistant, místo aby Home Assistant vystavoval entity do Apple Domácnosti.

## Nastavení a možnosti

Zařízení musí být odebrané z předchozího řadiče nebo připravené k párování. Potvrďte discovery a zadejte HomeKit kód. Wi‑Fi a Ethernet používají místní síť; Bluetooth vyžaduje funkční Bluetooth a Thread zařízení potřebuje odpovídající Thread infrastrukturu.

Typy entit závisejí na HomeKit službách výrobku. Párovací kód chraňte a zařízení nevystavujte do internetu. Home Assistant může být jen v jednom HomeKit párování současně, pokud výrobek nepodporuje více správců.

## Použití, bezpečnost a potíže

Prakticky lze lokálně připojit senzor nebo zásuvku bez účtu výrobce a použít je v automatizacích. U DIRIGERA či jiných bridge zařízení zkontrolujte, které příslušenství skutečně exportují.

Při nenalezení ověřte mDNS, stejnou síť, Bluetooth dosah a předchozí párování. Reset smaže vazby a může změnit entity; před ním zaznamenejte automatizace.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: HomeKit Device](https://www.home-assistant.io/integrations/homekit_controller/)
- [Apple: HomeKit accessory security](https://support.apple.com/guide/security/homekit-security-sec49613249e/web)

