---
title: "Victron Remote Monitoring v Home Assistantu: předpověď výroby"
seoTitle: "Victron VRM a Home Assistant: solární a spotřební předpovědi"
integrationName: "Victron Remote Monitoring"
description: "Připojte VRM pomocí přístupového tokenu a zobrazte předpověď výroby a spotřeby v Energy dashboardu."
cas: "11 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/victron-remote-monitoring-home-assistant.png"
obrazek_alt: "Cloudový portál Victron vytvářející předpověď solární výroby a spotřeby pro Home Assistant"
temata: ["Victron VRM", "Předpověď", "Fotovoltaika", "Spotřeba", "Energy dashboard"]
related: ["integrace/victron-gx-home-assistant", "integrace/victron-ble-home-assistant", "integrace/solax-power-home-assistant"]
translationKey: "integrations.victron-remote-monitoring-home-assistant"
---

Integrace **Victron Remote Monitoring (VRM)** načítá z cloudového portálu statistiky a předpověď výroby i spotřeby. Nabízí hodnoty pro aktuální a příští hodinu, dnešek, zítřek a několikadenní výhled včetně očekávaného času špičky. Nejde o lokální živé řízení systému; pro něj slouží Victron GX.

Předpověď vyžaduje instalaci s výrobou a měřením celé spotřeby a nejméně 30 dní historie ve VRM. V portálu otevřete **Preferences → Integrations → Access tokens**, vytvořte token a uložte jej do správce hesel. Token podle dokumentace poskytuje plný přístup k portálu včetně řízení, proto jej nikdy nevkládejte do dashboardu ani zprávy.

V Home Assistantu přidejte **Victron Remote Monitoring**, vložte token a vyberte instalaci. Integrace obnovuje cloudová data jednou za hodinu. V Energy dashboardu nejprve nastavte skutečnou solární výrobu; poté u ní vyberte VRM jako zdroj předpovědi.

## Scénáře

- Přesuňte ohřev vody nebo nabíjení na hodinu s nejvyšší očekávanou výrobou. Před spuštěním vždy ověřte i skutečný přetok.
- Večer upozorněte, že zítřejší výroba bude nízká, a doporučte odložení flexibilní spotřeby.

```yaml
alias: VRM – nízká výroba zítra
triggers:
  - trigger: time
    at: "19:00:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.vrm_estimated_energy_production_tomorrow
    below: 5
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Solární předpověď"
      message: "VRM očekává zítra méně než 5 kWh výroby."
mode: single
```

Nahraďte ID entity a práh podle instalace. Pokud autentizace selže, vytvořte nový token. Prázdný seznam lokalit znamená obvykle chybějící oprávnění. Chybějící předpověď může být normální během prvních 30 dní nebo při neúplném měření spotřeby. Při podezření na únik token okamžitě zrušte.

## Zdroje

- [Home Assistant: Victron Remote Monitoring](https://www.home-assistant.io/integrations/victron_remote_monitoring/)
- [Victron Energy: VRM API](https://vrm-api-docs.victronenergy.com/)

