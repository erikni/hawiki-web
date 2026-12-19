---
title: "Matter v Home Assistantu: server, Thread a přidání zařízení"
seoTitle: "Matter a Home Assistant: instalace, Thread a multi-admin"
integrationName: "Matter"
description: "Jak zprovoznit Matter Server, přidat Matter přes Wi‑Fi nebo Thread, sdílet zařízení pomocí multi-admin a řešit chyby."
cas: "18 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-01"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/matter-home-assistant.png"
obrazek_alt: "Matter zařízení přes Wi-Fi a Thread připojená k místnímu řadiči Home Assistant"
temata: ["Matter", "Thread", "Wi-Fi", "Multi-admin", "Lokální síť", "Automatizace"]
related: ["co-koupit/zigbee-wifi-thread-matter", "co-koupit/home-assistant-connect-zbt-2", "pomoc/zarizeni-nereaguje"]
translationKey: "integrations.matter-home-assistant"
---

Integrace **Matter** připojuje kompatibilní zařízení přes místní IP síť. Přístroj může používat Wi‑Fi, Ethernet nebo Thread; Matter je aplikační standard nad těmito přenosy, nikoli další druh rádia.

Home Assistant používá samostatný **Matter Server**, který spravuje fabric a komunikuje s integrací přes WebSocket. Doporučená a podporovaná cesta je Home Assistant OS s oficiální aplikací Matter Server. Container vyžaduje samostatný server a vlastní správu sítě.

## Co budete potřebovat

- aktuální Home Assistant a mobilní Companion app,
- QR kód nebo číselný instalační kód zařízení,
- pro Matter over Thread funkční Thread border router a předané přihlašovací údaje Thread sítě,
- IPv6 a multicast v místní síti bez blokace mezi potřebnými segmenty,
- telefon s Bluetooth pro úvodní commissioning.

Thread border router pouze propojuje Thread a domácí IP síť; není sám Matter řadičem. Home Assistant může využít také kompatibilní border router jiné platformy. Přenášená Matter komunikace je šifrovaná.

## Instalace a přidání nového zařízení

1. Otevřete **Nastavení → Zařízení a služby → Přidat integraci → Matter**.
2. Na Home Assistant OS potvrďte instalaci oficiální aplikace Matter Server.
3. V Companion app zvolte **Přidat Matter zařízení**, naskenujte QR kód a postupujte podle telefonu.
4. U zařízení Thread ověřte předem funkční border router a Thread síť.
5. Po dokončení otevřete zařízení v Home Assistantu a zkontrolujte dostupné entity.

QR kód si bezpečně uschovejte. Po továrním resetu jej budete potřebovat znovu. Přidávání nového zařízení není totéž jako sdílení zařízení již používaného v Apple Home, Google Home nebo jiné fabric.

## Multi-admin: sdílení mezi platformami

Matter dovoluje, aby jedno zařízení spravovalo více řadičů. V původní platformě nejdřív vytvořte nový párovací kód pro sdílení a potom jej přidejte do Home Assistantu jako existující zařízení. Nepoužívejte původní QR kód, pokud je zařízení už součástí jiné fabric.

Každý řadič má vlastní fabric a vlastní automatizace. Odebrání z jedné platformy nemusí odebrat zařízení ze všech. Před továrním resetem je proto nejdřív odstraňte z jednotlivých řadičů.

Podpora funkcí se řídí typem Matter zařízení a verzí standardu. Výrobce může ve své aplikaci nabízet funkce, které standardní clustery Matter nepřenášejí.

## Příklad 1: zhasnutí Matter světla při odchodu

Nahraďte ID skutečnou entitou a celý blok vložte do nové automatizace.

```yaml
alias: Matter – zhasnout světlo při odchodu
triggers:
  - trigger: state
    entity_id: person.jana
    from: "home"
    to: "not_home"
conditions: []
actions:
  - action: light.turn_off
    target:
      entity_id: light.matter_pracovna
mode: single
```

Automatizace používá běžnou světelnou entitu; samotný přenos přes Matter už řeší integrace.

## Příklad 2: upozornění na otevřené dveře

```yaml
alias: Matter – dveře otevřené pět minut
triggers:
  - trigger: state
    entity_id: binary_sensor.matter_terasa
    from: "off"
    to: "on"
    for: "00:05:00"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Otevřené dveře"
      message: "Dveře na terasu jsou otevřené déle než pět minut."
mode: single
```

## Když commissioning selže

- Aktualizujte Home Assistant, Companion app, Matter Server i firmware zařízení.
- Restartujte telefon a zařízení a zkontrolujte, že telefon používá správnou domácí síť.
- U Thread ověřte border router a předání Thread credentials; chyba o chybějícím border routeru není problém Wi‑Fi.
- Neoddělujte Matter Server, telefon a zařízení pravidly, která blokují mDNS, multicast nebo IPv6.
- Zařízení již přidané jinde sdílejte přes multi-admin; nepokoušejte se je přidat jako nové.
- Stáhněte diagnostiku integrace před resetem. Tovární reset mažе přístupové údaje a vyžaduje nový commissioning.

Matter je místní a sjednocuje základní ovládání napříč výrobci. Neznamená ale automaticky stejnou sadu funkcí ve všech platformách a neřeší kvalitu domácí Wi‑Fi či Thread sítě.

## Zdroje

- [Home Assistant: integrace Matter](https://www.home-assistant.io/integrations/matter/)
- [Home Assistant: vysvětlení Matter](https://www.home-assistant.io/connectivity/matter/)
- [Home Assistant: vysvětlení Thread](https://www.home-assistant.io/integrations/thread/)
- [Connectivity Standards Alliance: Matter](https://csa-iot.org/all-solutions/matter/)
