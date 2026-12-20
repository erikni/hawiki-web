---
title: "Jak zprovoznit Zigbee v Home Assistantu"
seoTitle: "Jak zprovoznit Zigbee v Home Assistantu krok za krokem"
description: "Od výběru koordinátoru přes ZHA nebo Zigbee2MQTT až po přidání prvního zařízení a kontrolu spojení."
cas: "5 minut čtení"
obtiznost: "Začátečník"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT", "Integrace"]
obrazek: "/assets/images/zigbee-zprovozneni-home-assistant.png"
obrazek_alt: "Tři kroky zprovoznění Zigbee: Home Assistant, připojený koordinátor a nalezený senzor."
translationKey: "zigbee.setup-home-assistant"
---

## Nejdřív zvolte jednu cestu

Home Assistant potřebuje pro vlastní Zigbee síť koordinátor a software. Nejjednodušší cesta pro začátek je **ZHA**, protože je součástí Home Assistantu. **Zigbee2MQTT** je samostatná služba, která navíc potřebuje MQTT broker. Obě možnosti jsou použitelné, ale jeden koordinátor nemohou řídit současně.

Před nákupem porovnejte podporu přesného adaptéru i zařízení. Pokud si nejste jistí, začněte články [Jak vybrat Zigbee adaptér](/zigbee/jak-vybrat-zigbee-adapter/) a [ZHA vs Zigbee2MQTT](/zigbee/zha-vs-zigbee2mqtt/).

## Varianta A: ZHA

1. Připojte podporovaný koordinátor. USB rádio dejte na kvalitní prodlužovací kabel mimo počítač, USB 3.0 zařízení a Wi‑Fi router.
2. V Home Assistantu otevřete **Nastavení → Zařízení a služby**. Automaticky nalezený adaptér můžete potvrdit; jinak zvolte **Přidat integraci**, vyhledejte **Zigbee Home Automation** a postupujte podle průvodce.
3. Zvolte správný sériový port a typ rádia, pokud je průvodce nerozpozná. Nastavení nevymýšlejte: ověřte je v dokumentaci adaptéru.
4. Po vytvoření sítě přidejte první zařízení přes stránku integrace Zigbee. Zařízení resetujte a uveďte do režimu párování podle návodu výrobce.

Podrobný postup párování popisuje článek [Jak funguje párování v ZHA](/zigbee/parovani-zarizeni-zha/).

## Varianta B: Zigbee2MQTT

Zigbee2MQTT potřebuje podporovaný koordinátor, MQTT broker a běžící službu Zigbee2MQTT. V konfiguraci nastavíte cestu k adaptéru a připojení k brokeru. Potom službu spustíte, v jejím rozhraní povolíte připojování zařízení a nové zařízení spárujete. Pro předání entit do Home Assistantu použijete integraci MQTT a discovery.

Konkrétní instalace se liší podle toho, zda používáte Home Assistant OS, kontejner nebo jiný systém. Držte se aktuálního instalačního postupu projektu a před spuštěním ověřte sériový port. Stejný port nesmí používat ZHA ani jiná služba.

## Jak poznat, že základ funguje

Po přidání zařízení zkontrolujte, že Home Assistant ukazuje jeho entity a že se změny stavu skutečně přenášejí. U zásuvky zkuste zapnutí a vypnutí, u senzoru vyvolejte změnu. Teprve potom vytvářejte automatizace.

První zařízení párujte v místě, kde bude fungovat. Pokud je příliš daleko, nejprve rozmístěte napájené Zigbee routery. Při výpadcích nepárujte všechno znovu: zkontrolujte napájení, baterii, rušení a dostupnost routerů. Praktické zásady shrnuje [Zigbee best practices](/zigbee/best-practices/).

## Zdroje

- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Zigbee2MQTT: Getting started](https://www.zigbee2mqtt.io/guide/getting-started/)
- [Zigbee2MQTT: Home Assistant integration](https://www.zigbee2mqtt.io/guide/usage/integrations/home_assistant.html)
