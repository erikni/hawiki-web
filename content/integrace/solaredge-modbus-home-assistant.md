---
title: "SolarEdge Modbus v Home Assistantu: rychlá lokální data"
seoTitle: "SolarEdge Modbus a Home Assistant: lokální fotovoltaika bez cloudu"
integrationName: "SolarEdge Modbus"
description: "Připojte střídač SolarEdge přes Modbus TCP, sledujte výrobu po sekundách a využijte baterii, měřič i řízení exportu."
cas: "17 minut čtení"
obtiznost: "Pokročilá"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/solaredge-modbus-home-assistant.png"
obrazek_alt: "Střídač SolarEdge poskytující lokální data o panelech, baterii a síti přes Modbus TCP do Home Assistantu"
temata: ["SolarEdge Modbus", "Modbus TCP", "Fotovoltaika", "Baterie", "Lokální síť"]
related: ["integrace/solaredge-home-assistant", "integrace/solax-power-home-assistant", "integrace/solar-log-home-assistant"]
translationKey: "integrations.solaredge-modbus-home-assistant"
---

Integrace **SolarEdge Modbus** čte střídač přímo v domácí síti přes Modbus TCP. Nepotřebuje účet, API klíč ani cloud a data přicházejí po několika sekundách. Je proto vhodná pro Energy dashboard i automatizace reagující na skutečný přetok. Cloudovou integraci SolarEdge můžete současně ponechat pro layout a statistiky jednotlivých panelů.

Podporovány jsou síťové jednofázové i třífázové střídače s Modbus TCP; dokumentace uvádí řadu SE modelů a očekává kompatibilitu i dalších zařízení se SunSpec rozhraním. Samostatné SolarEdge EV nabíječky podporované nejsou. Připojený měřič přidá import a export, baterie stav nabití a energetické toky.

## Zapnutí a nastavení

U novějšího střídače bez displeje krátce přepněte vypínač do polohy P, připojte se k jeho servisní Wi‑Fi, otevřete `http://172.16.0.1` a v **Site Communication** zapněte Modbus TCP. Starší modely mají volbu v menu displeje. Výchozí port bývá 1502 nebo 502 podle modelu a konfigurace. Nastavte střídači pevnou DHCP rezervaci.

V Home Assistantu přidejte **SolarEdge Modbus**, zadejte IP adresu, port a Modbus adresu. Ověřte model a sériové číslo. Výchozí rychlé dotazování nezkracujte; střídač obvykle dovolí jen jedno Modbus TCP spojení současně.

## Energy dashboard a automatizace

Použijte kumulativní výrobní energii, import a export měřiče a nabitou či vybitou energii baterie. Znaménka výkonu ověřte podle aktuálního toku.

```yaml
alias: SolarEdge Modbus – přebytek pro myčku
triggers:
  - trigger: numeric_state
    entity_id: sensor.solaredge_meter_power
    below: -1800
    for: "00:05:00"
conditions:
  - condition: state
    entity_id: input_boolean.mycka_pripravena
    state: "on"
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.mycka
mode: single
```

Příklad vložte do YAML editoru automatizace a nahraďte entity. Záporná hodnota zde předpokládá export; nejprve ověřte znaménko. Druhý vhodný scénář je upozornění na poruchový stav střídače.

## Ovládání a bezpečnost

Integrace může podle zařízení nabídnout čísla, volby a přepínače pro omezení výkonu, úložiště nebo export. Změny mají dopad na elektrárnu a distribuční pravidla. Používejte je jen s přesným porozuměním, zálohou původních hodnot a souhlasem instalatéra.

Modbus TCP není sám o sobě šifrovaný ani silně autentizovaný. Nevystavujte port do internetu, oddělte střídač firewallem a povolte přístup pouze Home Assistantu. Při výpadcích aktualizace hledejte druhého Modbus klienta, změněnou IP, vypnutou službu nebo nesprávný port. Chybějící baterie často znamená, že ji střídač nehlásí přes SunSpec nebo používá nepodporované rozložení registrů.

## Zdroje

- [Home Assistant: integrace SolarEdge Modbus](https://www.home-assistant.io/integrations/solaredge_modbus/)
- [SolarEdge: SunSpec Modbus technická dokumentace](https://knowledge-center.solaredge.com/sites/kc/files/sunspec-implementation-technical-note.pdf)

