---
title: "Victron GX v Home Assistantu: místní MQTT monitoring a ovládání"
seoTitle: "Victron GX a Home Assistant: Venus OS přes zabezpečené MQTT"
integrationName: "Victron GX"
description: "Připojte Cerbo GX a další zařízení Venus OS přes místní MQTT, sledujte energetický systém a omezte objem historie."
cas: "15 minut čtení"
obtiznost: "Pokročilá"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/victron-gx-home-assistant.png"
obrazek_alt: "Zařízení Victron GX propojující střídač, baterii, solární regulátor a nabíječku s Home Assistantem přes MQTT"
temata: ["Victron GX", "MQTT", "Venus OS", "Baterie", "Energy dashboard"]
related: ["integrace/victron-ble-home-assistant", "integrace/victron-remote-monitoring-home-assistant", "integrace/mqtt-home-assistant"]
translationKey: "integrations.victron-gx-home-assistant"
---

Integrace **Victron GX** komunikuje přímo s místním MQTT brokerem zařízení s Venus OS. Podporuje Cerbo GX, Venus GX, Color Control GX a připojené střídače MultiPlus či Quattro, regulátory, bateriové monitory, elektroměry a nabíječky elektromobilů. Poskytuje rychlé monitorování a u podporovaných entit také ovládání bez závislosti na VRM cloudu.

Na GX zařízení aktualizujte Venus OS, otevřete **Settings → Integrations → MQTT Access** a zkontrolujte **Local Network Security Profile**. Novější zařízení podporují párování tokenem. Home Assistant nejprve zkouší šifrované MQTT na portu 8883; pokud není dostupné, zkusí nešifrovaný port 1883. Pro běžnou domácí síť upřednostněte profil Secured a TLS.

Home Assistant může GX objevit automaticky. Při párování zapněte na dvě minuty **Settings → Integrations → MQTT Devices → Pairing mode** a v Home Assistantu potvrďte přidání. U staršího zařízení zadejte IP adresu, port a heslo nastavené v profilu zabezpečení.

## Data, řízení a Energy dashboard

Entity se aktualizují při přijetí nové MQTT hodnoty. Podle připojené sestavy uvidíte stav baterie, DC a AC výkon, síť, výrobu, spotřebu, nabíječky, alarmy a provozní režimy. Než použijete ovládací entity, ověřte přesný význam v dokumentaci zařízení a začněte notifikacemi.

- Upozorněte na nízkou baterii nebo alarm střídače.
- Povolte flexibilní zátěž pouze při dostatečném přebytku a zároveň vysokém stavu baterie.

```yaml
alias: Victron GX – nízká baterie
triggers:
  - trigger: numeric_state
    entity_id: sensor.victron_system_battery_state_of_charge
    below: 25
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Victron GX"
      message: "Stav baterie klesl pod 25 %."
mode: single
```

Nahraďte ID entity podle své instalace. Kumulativní energetické senzory lze přidat do Energy dashboardu, pokud mají správnou jednotku a stavovou třídu.

## Databáze a řešení problémů

GX může vytvářet mnoho rychle se měnících entit. Nepotřebné entity vypněte; vybrané diagnostické hodnoty lze vyloučit z Recorderu v `configuration.yaml`. Při problému nejdřív ověřte, že jsou zařízení ve stejné síti, MQTT Access je zapnutý a port 8883 nebo 1883 neblokuje firewall. Chyba tokenu vyžaduje nové párovací okno; změna hesla spustí reautentizaci.

MQTT broker ani vzdálenou konzoli nevystavujte do internetu. Používejte zabezpečený profil a povolte jen služby, které potřebujete.

## Zdroje

- [Home Assistant: integrace Victron GX](https://www.home-assistant.io/integrations/victron_gx/)
- [Victron Energy: konfigurace Venus GX a MQTT](https://www.victronenergy.com/media/pg/Venus_GX/en/configuration.html)
- [Victron Energy: zabezpečení Venus OS 3.50](https://www.victronenergy.com/blog/2024/10/30/venus-os-v3-50-new-user-interface-security-and-generator-improvements)

