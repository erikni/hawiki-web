---
title: "Tesla Powerwall v Home Assistantu: lokální tok energie a záloha"
seoTitle: "Tesla Powerwall a Home Assistant: baterie a Energy dashboard"
integrationName: "Tesla Powerwall"
description: "Připojte Powerwall lokálně, sledujte baterii, dům, síť a soláry a bezpečně pracujte s režimem off-grid."
cas: "13 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/tesla-powerwall-home-assistant.png"
obrazek_alt: "Domácí baterie Powerwall, solární panely a rozvodná síť zobrazené v Home Assistantu"
temata: ["Tesla Powerwall", "Baterie", "Záložní napájení", "Energy dashboard", "Lokální síť", "Wi-Fi"]
related: ["integrace/tesla-fleet-home-assistant", "integrace/solaredge-home-assistant", "integrace/victron-gx-home-assistant"]
translationKey: "integrations.tesla-powerwall-home-assistant"
---

Integrace **Tesla Powerwall** komunikuje s Backup Gateway nebo Powerwallem v místní síti. Podporuje Powerwall 2 a omezeně Powerwall 3; Powerwall 1 podporovaný není. Data zůstávají dostupná i bez cloudového API, ale samotný systém Tesla se může nadále připojovat k internetu kvůli aplikaci, podpoře a aktualizacím.

Potřebujete lokální IP adresu a heslo. U Backup Gateway použijte posledních pět znaků hesla uvnitř brány; pokud samostatné heslo není, dokumentace doporučuje posledních pět znaků sériového čísla brány z aplikace Tesla. Zařízení může Home Assistant objevit automaticky.

## Nastavení a entity

Otevřete **Nastavení → Zařízení a služby**, vyberte objevený Powerwall nebo přidejte integraci ručně. Zadejte IP adresu a heslo a po dokončení nastavte v routeru rezervaci adresy.

Powerwall 2 poskytuje souhrnný tok baterie, domu, sítě a solárů, stav nabití, rezervu pro výpadek, elektrické veličiny a celoživotní importy a exporty energie. Přepínač Off‑Grid simuluje výpadek sítě. Používejte jej pouze při bezpečném zapojení a podle pokynů Tesla; není určen k neřízenému experimentování.

Powerwall 3 má omezenější místní API. Chybí mimo jiné off-grid přepínač, nastavení rezervy a senzory jednotlivých baterií. Souhrnný tok, nabití a celoživotní energie zůstávají dostupné.

## Energy dashboard a scénáře

Do Energy dashboardu přidejte celoživotní senzory importu a exportu s jednotkou kWh. Okamžitý výkon baterie je podle dokumentace záporný při nabíjení; ověřte proto směr v grafu.

- Upozorněte domácnost, když vypadne síť a stav baterie klesne pod zvolenou rezervu.
- Odložte flexibilní spotřebič, pokud dům právě odebírá vysoký výkon z baterie. Automatizace by měla jen doporučit nebo vypnout bezpečně ovladatelnou zátěž, nikoli zasahovat do ochranného systému.

Příklad vložte do YAML editoru automatizace a nahraďte entity i notifikační službu:

```yaml
alias: Powerwall – nízká baterie při výpadku
triggers:
  - trigger: numeric_state
    entity_id: sensor.powerwall_charge
    below: 25
conditions:
  - condition: state
    entity_id: binary_sensor.powerwall_grid_status
    state: "off"
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Powerwall"
      message: "Síť je mimo provoz a baterie klesla pod 25 %."
mode: single
```

## Bezpečnost a chyby

Bránu nevystavujte do internetu. Použijte oddělenou IoT síť a povolte komunikaci z Home Assistantu. Pokud se integrace nepřipojí, ověřte IP adresu, posledních pět znaků správného údaje a dostupnost brány z téže sítě. Po aktualizaci firmwaru mohou dostupné entity změnit chování; zejména u Powerwall 3 vycházejte z aktuálního seznamu omezení.

## Zdroje

- [Home Assistant: integrace Tesla Powerwall](https://www.home-assistant.io/integrations/powerwall/)
- [Tesla: dokumentace pro majitele Powerwall](https://www.tesla.com/support/energy/powerwall/documents/documents)
- [Tesla: připojení Powerwallu k Wi‑Fi](https://www.tesla.com/support/energy/powerwall/mobile-app/connecting-powerwall-wi-fi)

