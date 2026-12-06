---
title: "Tesla Wall Connector v Home Assistantu: lokální přehled nabíjení"
seoTitle: "Tesla Wall Connector a Home Assistant: energie a výkon"
integrationName: "Tesla Wall Connector"
description: "Lokální monitoring Tesla Wall Connector Gen 3, senzory nabíjení, Energy dashboard a časté chyby."
cas: "9 minut čtení"
obtiznost: "Snadná"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/tesla-wall-connector-home-assistant.png"
obrazek_alt: "Nástěnná nabíječka elektromobilu propojená přes domácí Wi-Fi s Home Assistantem"
temata: ["Tesla Wall Connector", "Elektromobil", "Nabíjení", "Energy dashboard", "Lokální síť"]
related: ["integrace/tesla-fleet-home-assistant", "integrace/tessie-home-assistant", "integrace/tesla-powerwall-home-assistant"]
translationKey: "integrations.tesla-wall-connector-home-assistant"
---

Integrace **Tesla Wall Connector** sleduje Wall Connector třetí generace přes místní Wi‑Fi. Nepotřebuje cloudový účet a data obnovuje přibližně každých 30 sekund. Jde o monitoring: dokumentace Home Assistantu neuvádí přepínač pro spuštění, zastavení ani změnu proudu.

## Připojení a senzory

Wall Connector nejprve připojte k domácí 2,4GHz Wi‑Fi podle instalačního průvodce Tesla. V routeru mu nastavte stálou adresu. Potom otevřete **Nastavení → Zařízení a služby**; automaticky nalezené zařízení potvrďte, nebo zvolte **Přidat integraci → Tesla Wall Connector** a zadejte IP adresu.

Podle zapojení získáte energii relace a celkovou energii, výkon, proud a napětí jednotlivých fází, frekvenci sítě, teploty, stav stykače, připojení vozidla a sílu Wi‑Fi. Pro jednofázové nebo split-phase zapojení vyberte správnou volbu, protože ovlivňuje výpočet celkového výkonu.

Celkovou energii lze přidat do Energy dashboardu jako spotřebu nabíjení. Před použitím ověřte, že senzor roste v kWh a po relaci se nevynuluje. Výkon ve W použijte jen pro živý přehled.

Praktická automatizace může po odpojení vozidla oznámit energii poslední relace nebo upozornit na neobvykle vysokou teplotu. Bezpečnostní limity ani jištění automatizací neměňte; ty patří do odborného uvedení nabíječky do provozu.

## Soukromí a řešení potíží

Lokální čtení udržuje provozní data v domácí síti. Nabíječku nevystavujte do internetu a oddělte ji od nedůvěryhodných zařízení. Tesla doporučuje připojení k Wi‑Fi také kvůli aktualizacím firmwaru.

Při nedostupnosti ověřte IP adresu, dosah 2,4GHz sítě a oddělení klientů v routeru. Chybné součty výkonu obvykle znamenají nesprávně zvolený typ fází. Integrace podporuje Gen 3; starší generace tímto místním rozhraním pokryté nejsou. Článek vychází z dokumentace a není měřením konkrétní instalace.

## Zdroje

- [Home Assistant: Tesla Wall Connector](https://www.home-assistant.io/integrations/tesla_wall_connector/)
- [Tesla: instalační příručka Wall Connector Gen 3](https://www.tesla.com/sites/default/files/support/charging/Gen3_WallConnector_Installation_Manual.pdf)
