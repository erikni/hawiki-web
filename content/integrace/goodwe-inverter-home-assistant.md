---
title: "GoodWe v Home Assistantu: lokální data ze střídače"
seoTitle: "GoodWe a Home Assistant: lokální fotovoltaika a baterie"
integrationName: "GoodWe Inverter"
description: "Jak připojit podporovaný střídač GoodWe po místní síti a použít výrobu, síť i baterii v Energy dashboardu."
cas: "11 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/goodwe-inverter-home-assistant.png"
obrazek_alt: "Střídač GoodWe, solární panely a domácí baterie propojené s Home Assistantem"
temata: ["GoodWe", "Fotovoltaika", "Baterie", "Energy dashboard", "Lokální síť"]
related: ["integrace/growatt-home-assistant", "integrace/solax-power-home-assistant", "integrace/solaredge-modbus-home-assistant"]
translationKey: "integrations.goodwe-inverter-home-assistant"
---

Integrace **GoodWe Inverter** čte údaje ze střídače v místní síti. Podporuje rodiny ET, EH, BT, BH, ES, EM, DT, MS, D-NS, XS a BP, ale dostupné entity závisejí na modelu, firmwaru, měřiči a baterii. Výhodou je lokální provoz bez závislosti na cloudu SEMS.

## Příprava a přidání

Střídač nebo komunikační modul připojte do stejné dosažitelné sítě jako Home Assistant a v routeru mu rezervujte IP adresu. Integrace obvykle komunikuje přes UDP port 8899. U některých novějších modulů je nutné v aplikaci SolarGo povolit Modbus TCP a mít aktuální ARM firmware; nastavení se proto může lišit podle donglu.

Otevřete **Nastavení → Zařízení a služby → Přidat integraci → GoodWe Inverter**, zadejte IP adresu a dokončete průvodce. Potom porovnejte okamžitý výkon a energetické součty se SEMS nebo displejem. Výchozí interval je deset sekund. Pokud se lokální čtení střetává se SEMS, dokumentace doporučuje prodloužit jej na 30 až 60 sekund.

## Energy dashboard a automatizace

U řad ET a EH dokumentace doporučuje pro síť senzory Meter Total Energy Export a Import, pro výrobu Total PV Generation a pro baterii Total Battery Charge a Discharge. Vždy vybírejte energii v kWh, ne výkon ve W. U jiných modelů se názvy mohou lišit.

Přebytek lze využít pro ohřev vody nebo nabíjení auta. Automatizaci spouštějte až po několika minutách stabilního exportu a ponechte rezervu pro běžnou spotřebu. Chráněná síťová a bateriová nastavení neměňte bez pokynů výrobce nebo instalatéra.

## Bezpečnost a potíže

Střídač nevystavujte do internetu. Umístěte jej do důvěryhodné IoT sítě a povolte komunikaci jen Home Assistantu. Pokud přidání selže, ověřte IP adresu, dosah Wi‑Fi, port 8899 a nastavení komunikačního modulu. Chybějící tok do sítě obvykle souvisí s elektroměrem nebo tím, že jej daný model neposkytuje. Tento článek popisuje dokumentované chování, nikoli test konkrétní instalace.

## Zdroje

- [Home Assistant: integrace GoodWe](https://www.home-assistant.io/integrations/goodwe/)
- [GoodWe: SEMS a technická podpora](https://en.goodwe.com/sems)
