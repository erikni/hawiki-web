---
title: "Victron BLE v Home Assistantu: baterie a regulátory přes Bluetooth"
seoTitle: "Victron BLE a Home Assistant: Instant Readout přes Bluetooth"
integrationName: "Victron BLE"
description: "Přidejte podporovaná zařízení Victron přes šifrovaný Bluetooth Instant Readout bez cloudového účtu."
cas: "11 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/victron-ble-home-assistant.png"
obrazek_alt: "Bateriový monitor a solární regulátor Victron vysílající šifrovaná data Bluetooth do Home Assistantu"
temata: ["Victron BLE", "Bluetooth", "Instant Readout", "Baterie", "Solární regulátor"]
related: ["integrace/victron-gx-home-assistant", "integrace/victron-remote-monitoring-home-assistant", "integrace/bluetooth-home-assistant"]
translationKey: "integrations.victron-ble-home-assistant"
---

Integrace **Victron BLE** pasivně přijímá šifrované vysílání Instant Readout. Nepotřebuje cloud ani trvalé párování. Podporuje například SmartShunt a BMV, SmartSolar a BlueSolar MPPT, nabíječky Blue Smart, Orion, některá zařízení VE.Bus, Lynx a chytré bateriové prvky. Přesný seznam se vyvíjí; nepodporované zařízení může zobrazit jen sílu signálu.

Nejdřív zprovozněte integraci Bluetooth v Home Assistantu a zajistěte přijímač v dosahu. U vzdálené technické místnosti pomůže Bluetooth proxy. V aplikaci VictronConnect otevřete zařízení, **Nastavení → Product Info**, zapněte **Instant Readout via Bluetooth** a přes **Show** zkopírujte jeho jedinečný šifrovací klíč.

V Home Assistantu otevřete objevené zařízení Victron BLE a vložte klíč. Každé zařízení má vlastní klíč. Uložte jej jako heslo: kdokoli v rádiovém dosahu s klíčem může vysílání číst.

## Scénáře

- U bateriového monitoru upozorněte na nízké nabití nebo neobvyklé napětí.
- U solárního regulátoru sledujte nabíjecí výkon a upozorněte, pokud během očekávaného slunečního období dlouho nepřicházejí data.

```yaml
alias: Victron BLE – nízký stav baterie
triggers:
  - trigger: numeric_state
    entity_id: sensor.smartshunt_state_of_charge
    below: 30
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Victron"
      message: "Baterie klesla pod 30 %."
mode: single
```

Blok vložte do YAML editoru automatizace a nahraďte entity.

Pokud vidíte jen RSSI, ověřte podporu modelu a znovu zkopírujte klíč. Když se zařízení neobjeví, ukončete aktivní spojení telefonu ve VictronConnect — během spojení nemusí zařízení vysílat reklamy — a zkontrolujte dosah i Bluetooth proxy. Aktualizace přicházejí tak často, jak je zařízení vysílá; tato integrace není určena k ovládání.

## Zdroje

- [Home Assistant: integrace Victron BLE](https://www.home-assistant.io/integrations/victron_ble/)
- [Victron Energy: Instant Readout a šifrovací údaje](https://www.victronenergy.com/media/pg/Blue_Smart_IP67_Charger_230V_manual/en/monitoring---bsc---psc.html)

