---
title: "ESPHome v Home Assistantu: nastavení a použití"
seoTitle: "ESPHome v Home Assistantu: nastavení a použití"
integrationName: "ESPHome"
description: "Integrace ESPHome propojuje zařízení s firmwarem ESPHome přes nativní místní API. Samotná integrace není totéž co ESPHome Device Builder, ve kterém se firmware vytváří a nahrává."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/esphome-home-assistant.png"
obrazek_alt: "ESPHome propojená s Home Assistantem"
temata: ["ESPHome", "Home Assistant", "Integrace", "Soukromí", "Bluetooth", "Wi-Fi"]
related: ["integrace/matter-home-assistant", "integrace/mqtt-home-assistant", "integrace/home-assistant-cloud-home-assistant"]
translationKey: "integrations.esphome-home-assistant"
---

Integrace ESPHome propojuje zařízení s firmwarem ESPHome přes nativní místní API. Samotná integrace není totéž co ESPHome Device Builder, ve kterém se firmware vytváří a nahrává.

## Nastavení a možnosti

Zařízení se často najde automaticky. Při ručním přidání zadejte hostitele a šifrovací klíč API z konfigurace zařízení. Doporučené šifrování chraňte a nepoužívejte stejné tajemství ve veřejných ukázkách.

Senzory, světla, spínače, aktualizace a další komponenty se vytvoří podle firmware. Zařízení může fungovat i při výpadku internetu. Bluetooth proxy rozšiřuje dosah Home Assistant Bluetooth, ale vyžaduje správně navrženou síť proxy.

## Použití, bezpečnost a potíže

Prakticky lze vytvořit vlastní teplotní senzor nebo ovladač relé a bezpečně jej automatizovat. Aktualizace a logy pomáhají diagnostice, ale vzdálené aktualizace provádějte jen při stabilním napájení.

Při nedostupnosti ověřte DNS nebo IP, port nativního API, klíč, Wi‑Fi a log zařízení. Změna názvu může změnit adresu; nastavte rezervaci DHCP a nepovolujte API z internetu.

+
## Co ověřit před automatizací

Než podle integrace spustíte pravidelnou automatizaci, několik dní sledujte dostupnost entit a jejich skutečné hodnoty. Ověřte chování po restartu Home Assistantu, výpadku internetu nebo změně IP adresy. U ovládacích akcí začněte vratným a bezpečným krokem; kritické zařízení nejprve vyzkoušejte ručně.

- Nahraďte ID entit vlastními hodnotami a nepřebírejte názvy ze screenshotů či cizí instalace.
- Nastavte zpoždění nebo podmínku, aby krátký výpadek nevyvolal opakované příkazy.
- Citlivé účty, tokeny a párovací kódy neukládejte do veřejného repozitáře.
- Po aktualizaci firmwaru nebo integrace zkontrolujte entity a protokol dříve, než se na automatizaci znovu spolehnete.

Při výběru alternativ porovnejte místní provoz, dostupné entity, vzdálený přístup a náročnost správy. Integrace nenahrazuje bezpečnostní funkce výrobku, jeho oficiální aplikaci ani odbornou instalaci.


## Zdroje

- [Home Assistant: ESPHome](https://www.home-assistant.io/integrations/esphome/)
- [ESPHome: native API](https://esphome.io/components/api/)

