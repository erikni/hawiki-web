---
title: "ZHA v Home Assistantu: koordinátor, mesh a párování Zigbee"
seoTitle: "ZHA a Home Assistant: instalace, párování a Zigbee mesh"
integrationName: "ZHA"
description: "Praktický návod na ZHA: výběr koordinátoru, instalace, párování Zigbee zařízení, kanály, mesh, záloha a automatizace."
cas: "18 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-01"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/zha-home-assistant.png"
obrazek_alt: "Zigbee koordinátor propojený v domácí mesh síti se světly, zásuvkou a senzory"
temata: ["ZHA", "Zigbee", "Mesh", "Koordinátor", "Automatizace"]
related: ["zigbee/zha-vs-zigbee2mqtt", "co-koupit/home-assistant-connect-zbt-2", "pomoc/zarizeni-nereaguje"]
translationKey: "integrations.zha-home-assistant"
---

Integrace **Zigbee Home Automation (ZHA)** připojuje Zigbee zařízení přímo k Home Assistantu. Potřebuje jeden koordinátor, například Home Assistant Connect ZBT-2, a vytvoří vlastní Zigbee síť. Světla, zásuvky, tlačítka a senzory pak mohou fungovat místně bez cloudu výrobce.

ZHA je součástí Home Assistantu, takže nepotřebuje MQTT ani samostatnou aplikaci. Alternativou je Zigbee2MQTT; jeden koordinátor však nemůže současně obsluhovat obě řešení.

## Co budete potřebovat

- podporovaný Zigbee koordinátor s aktuálním firmwarem,
- USB prodlužovací kabel, pokud je koordinátor u serveru nebo USB 3 zařízení,
- napájené Zigbee routery, například zásuvky, pro větší domácnost,
- zařízení, které lze resetovat a uvést do párovacího režimu.

Koordinátor zakládá síť a uchovává její důležité údaje. Trvale napájené prvky obvykle fungují jako routery a rozšiřují mesh. Bateriové senzory bývají koncová zařízení a síť dále nešíří. Kompatibilita závisí na konkrétním modelu a jeho implementaci Zigbee; stejné logo nezaručuje všechny funkce.

## Instalace a volba kanálu

1. Připojte koordinátor a restartujte Home Assistant.
2. Otevřete **Nastavení → Zařízení a služby**. Objevený adaptér nastavte, nebo zvolte **Přidat integraci → Zigbee Home Automation**.
3. Vyberte sériové zařízení. U ručního zadání použijte stabilní cestu z `/dev/serial/by-id/`, nikoli proměnlivé `/dev/ttyUSB0`.
4. Nechte ZHA rozpoznat typ rádia a vytvořit síť.
5. Hned poté vytvořte zálohu koordinátoru v nastavení ZHA.

Zigbee pracuje v pásmu 2,4 GHz vedle Wi‑Fi. Výchozí kanál neměňte bez důvodu: změna může vyžadovat, aby si zařízení novou síť znovu našla. Při rušení nejdřív oddělte koordinátor od USB 3, zkontrolujte Wi‑Fi kanály a umístění routerů. Plán kanálů připravte před přidáním desítek zařízení.

## Párování a budování mesh

V integraci ZHA zvolte **Přidat zařízení**, teprve potom resetujte nový prvek podle výrobce. Párujte jej nejdřív blízko koordinátoru a následně přesuňte na cílové místo. U zařízení dříve připojeného k jiné bráně je tovární reset nutný.

Mesh nevznikne okamžitě dokonalý. Nejprve rozmístěte napájené routery, potom bateriové senzory. Kovové rozvaděče, železobeton a velká vzdálenost signál tlumí. Zobrazení topologie je diagnostická pomůcka, ne přesná mapa kvality v reálném čase.

ZHA může nabídnout světla, spínače, senzory, zámky, rolety, klimatizaci, události a další entity. Skutečné ID vždy ověřte v **Nastavení → Zařízení a služby → Entity**.

## Příklad 1: pohyb rozsvítí chodbu

Vložte celý blok do YAML editoru jedné automatizace a nahraďte obě ID.

```yaml
alias: ZHA – světlo při pohybu
triggers:
  - trigger: state
    entity_id: binary_sensor.chodba_pohyb
    from: "off"
    to: "on"
conditions:
  - condition: sun
    after: sunset
    before: sunrise
actions:
  - action: light.turn_on
    target:
      entity_id: light.chodba
  - delay: "00:02:00"
  - action: light.turn_off
    target:
      entity_id: light.chodba
mode: restart
```

Režim `restart` obnoví dvouminutové čekání při dalším pohybu. Pro spolehlivější výsledek lze použít samostatný časovač nebo čekání na konec pohybu.

## Příklad 2: slabá baterie senzoru

```yaml
alias: ZHA – slabá baterie dveřního senzoru
triggers:
  - trigger: numeric_state
    entity_id: sensor.vstupni_dvere_baterie
    below: 20
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Slabá Zigbee baterie"
      message: "Dveřní senzor má méně než 20 % baterie."
mode: single
```

Hodnota baterie je orientační a některé modely ji aktualizují nepravidelně.

## Záloha, migrace a řešení potíží

Před výměnou adaptéru vytvořte zálohu sítě v ZHA. Podporovaná migrace umí přenést síť na nový koordinátor, ale postupujte přes průvodce; nekopírujte pouze sériovou cestu. Záloha Home Assistantu a záloha Zigbee rádia řeší odlišné části obnovy.

- **Zařízení se nenajde:** resetujte je, přibližte ke koordinátoru a dočasně povolte přidávání.
- **Po přesunu vypadává:** doplňte napájený router a vyčkejte, až se síť přeuspořádá.
- **ZHA se nespustí:** ověřte sériovou cestu, přístup ke koordinátoru a že port nepoužívá jiná aplikace.
- **Chybí funkce:** zkontrolujte podporu modelu a aktualizaci Home Assistantu; výrobce může používat nestandardní clustery.
- **Pomalé OTA:** firmware zařízení se aktualizuje podle podpory výrobce a může trvat dlouho. Bateriové zařízení udržujte vzhůru jen podle jeho návodu.

ZHA je vhodné pro uživatele, kteří chtějí jednoduché místní Zigbee přímo v Home Assistantu. Zigbee2MQTT nabízí jiný seznam podporovaných zařízení a podrobnější nástroje, ale přidává MQTT a samostatnou službu. Podrobné srovnání najdete v článku [ZHA vs Zigbee2MQTT](/zigbee/zha-vs-zigbee2mqtt/).

## Zdroje

- [Home Assistant: Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: přehled Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant: Connect ZBT-2](https://www.home-assistant.io/connect/zbt-2/)
- [zigpy: podporovaná rádia](https://github.com/zigpy/zigpy)
