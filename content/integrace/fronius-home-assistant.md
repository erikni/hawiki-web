---
title: "Fronius v Home Assistantu: místní data ze střídače"
seoTitle: "Fronius a Home Assistant: lokální monitoring fotovoltaiky"
integrationName: "Fronius"
description: "Připojte střídač Fronius přes místní Solar API, sledujte výrobu, elektroměr, baterii a připravte data pro Energy dashboard."
cas: "11 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/fronius-home-assistant.png"
obrazek_alt: "Fotovoltaický střídač Fronius předávající místní energetická data do Home Assistantu"
temata: ["Fronius", "Fotovoltaika", "Solar API", "Energy dashboard", "Lokální data"]
related: ["integrace/enphase-envoy-home-assistant", "integrace/solaredge-modbus-home-assistant", "integrace/solax-power-home-assistant"]
translationKey: "integrations.fronius-home-assistant"
---

Integrace **Fronius** čte údaje ze střídače nebo dataloggeru v místní síti pomocí Fronius Solar API. Nepotřebuje cloud pro běžné odečty a podle zapojení může spojit výrobu, spotřebu, síť, baterii, elektroměr i Ohmpilot do jednoho energetického přehledu.

## Podporované zařízení a příprava

Home Assistant uvádí řady Agilo, Eco, Galvo, GEN24, IG Plus, Primo, Symo, Symo Hybrid, Tauro a Verto s integrovaným Datamanagerem nebo Datalogger Web. Podporované příslušenství se zobrazí jen tehdy, když je připojené a střídač je přes rozhraní poskytuje.

Střídači nastavte rezervaci DHCP. U GEN24 s firmwarem 1.14.1 a novějším musí být v jeho webovém rozhraní povolené **Solar API**. Změny síťových a instalačních parametrů svěřte osobě, která zná elektrické zapojení; integrace nenahrazuje konfiguraci střídače.

V Home Assistantu otevřete **Nastavení → Zařízení a služby**. Nalezený Fronius potvrďte, nebo vyberte **Přidat integraci → Fronius** a zadejte IP adresu či název hostitele. Volitelný Modbus TCP na portu 502 zpřístupňuje další údaje SunSpec, například hodnoty jednotlivých stringů. Zapínejte jej pouze tehdy, když jej skutečně potřebujete a máte jej správně zabezpečený v místní síti.

## Data a Energy dashboard

Tok výkonu se aktualizuje přibližně po deseti sekundách, údaje střídače, elektroměru a baterie po minutě a datalogger zhruba po hodině. Různé intervaly jsou normální; nečekejte, že všechny karty změní hodnotu současně.

Do Energy dashboardu vybírejte kumulativní senzory energie v kWh, nikoli okamžitý výkon ve W. Před uložením zkontrolujte názvy importu, exportu, výroby a spotřeby proti fyzickému zapojení elektroměru.

- Přebytek výroby lze použít k odloženému zapnutí ohřevu vody, ale s minimální dobou výkonu a bezpečnostní podmínkou.
- Denní výrobu porovnávejte s vlastní historií; samotný pokles bez znalosti počasí nedokazuje závadu panelů.

## Bezpečnost a potíže

Solar API i Modbus ponechte dostupné pouze z důvěryhodné lokální sítě a nevystavujte je přímo internetu. Integrace může u některých sestav nabídnout řídicí funkce, jejich dostupnost však závisí na modelu a nastavení. Limity střídače neměňte bez znalosti podmínek distributora a instalace.

Při chybě spojení ověřte IP adresu, povolené Solar API a přístup mezi VLAN. Nesmyslné znaménko výkonu nebo chybějící spotřeba často souvisí se směrem a nastavením elektroměru. Po aktualizaci firmwaru nejprve ověřte data ve webovém rozhraní Fronius a až poté upravujte Home Assistant.

## Zdroje

- [Home Assistant: integrace Fronius](https://www.home-assistant.io/integrations/fronius/)
- [Fronius: Solar API JSON](https://www.fronius.com/en/solar-energy/installers-partners/technical-data/all-products/system-monitoring/open-interfaces/fronius-solar-api-json-)
