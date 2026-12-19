---
type: hub
title: "Bluetooth v Home Assistantu"
seoTitle: "Bluetooth v Home Assistantu: BLE, proxy a BTHome"
description: "Zjistěte, jak Home Assistant přijímá Bluetooth Low Energy zařízení, kdy použít místní adaptér nebo proxy a jak řešit dosah."
kontrola_zdroju: "2026-12-18"
translationKey: "bluetooth.index"
---

## Co znamená Bluetooth v Home Assistantu

Home Assistant podporuje zařízení **Bluetooth Low Energy (BLE)**, například teploměry, senzory, zámky nebo tlačítka. Bluetooth Classic a Bluetooth audio, tedy běžné reproduktory a sluchátka, tato integrace nepodporuje. Samotné zachycení signálu ještě nemusí vytvořit entity: Home Assistant potřebuje také integraci pro konkrétní zařízení nebo vysílaný formát, například BTHome.

Bluetooth má kratší dosah než běžná domácí Wi‑Fi. Překážky, kovové rozvaděče a umístění počítače s Home Assistantem proto mohou rozhodnout, zda bude senzor spolehlivě dostupný.

## Adaptér, nebo Bluetooth proxy

Místní adaptér je rádio připojené přímo k systému s Home Assistantem. Hodí se pro menší prostor a jednoduchý začátek. USB adaptér je vhodné oddálit krátkým prodlužovacím kabelem od počítače a dalších zdrojů rušení.

**Bluetooth proxy** přijímá signál jinde v domácnosti a předává jej do Home Assistantu přes Ethernet nebo Wi‑Fi. Proxy může rozšířit pokrytí do dalších místností. Některé proxy pouze poslouchají vysílané zprávy, jiné zvládnou také aktivní spojení se zařízením. Před nákupem proto ověřte požadavky konkrétní integrace, ne jen přítomnost slova Bluetooth.

## BLE, BTHome a Bluetooth proxy nejsou totéž

- **BLE** je úsporná varianta Bluetooth používaná mnoha bateriovými zařízeními.
- **BTHome** je formát, kterým zařízení mohou vysílat naměřené hodnoty přes BLE; může používat šifrování.
- **Bluetooth proxy** je cesta, kterou se signál dostane k Home Assistantu.
- **Integrace zařízení** převádí přijatá data na zařízení a entity v Home Assistantu.

## Jak začít

Otevřete **Nastavení → Připojení → Bluetooth** a zkontrolujte dostupné adaptéry a proxy. Potom přejděte do **Nastavení → Zařízení a služby** a podívejte se na objevená zařízení. Pokud se senzor neukáže, ověřte baterii, vzdálenost, podporovanou integraci a to, zda vyžaduje aktivní spojení.

Dosah řešte postupně: nejprve přesuňte senzor nebo adaptér, potom vyzkoušejte proxy blíže k zařízení. Nekupujte více proxy bez ověření, zda problém opravdu způsobuje rádiový dosah.

## Zdroje

- [Home Assistant: Bluetooth](https://www.home-assistant.io/connectivity/bluetooth/)
- [Bluetooth SIG: Bluetooth Low Energy](https://www.bluetooth.com/bluetooth-resources/the-bluetooth-low-energy-primer/)
