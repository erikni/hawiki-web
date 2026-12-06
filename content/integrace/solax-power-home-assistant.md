---
title: "SolaX Power v Home Assistantu: lokální data ze střídače"
seoTitle: "SolaX Power a Home Assistant: fotovoltaika a baterie"
integrationName: "SolaX Power"
description: "Jak připojit střídač SolaX po místní síti, zobrazit výrobu, baterii a přetoky a nastavit Energy dashboard."
cas: "12 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/solax-power-home-assistant.png"
obrazek_alt: "Solární panely, domácí baterie a střídač propojené místní sítí s Home Assistantem"
temata: ["SolaX Power", "Fotovoltaika", "Baterie", "Energy dashboard", "Lokální síť"]
related: ["integrace/solaredge-home-assistant", "integrace/solaredge-modbus-home-assistant", "integrace/tesla-powerwall-home-assistant"]
translationKey: "integrations.solax-power-home-assistant"
---

Integrace **SolaX Power** čte údaje přímo ze střídače v domácí síti. Nepotřebuje účet SolaXCloud ani internet: podporovaný střídač nebo jeho Wi‑Fi adaptér zpřístupňuje místní REST API. Home Assistant tak může zobrazovat okamžitou výrobu, výkon baterie, stav nabití a tok do distribuční sítě.

Nejdřív ověřte, že je střídač připojený ke stejné síti jako Home Assistant a má stálou IP adresu. Dostupné entity závisejí na modelu, firmwaru, měřiči a baterii. Integrace model obvykle rozpozná sama; pokud najde více možností, nabídne výběr. Jde především o čtení dat, nikoli o univerzální nástroj pro změnu provozních parametrů střídače.

## Přidání integrace

1. V routeru zjistěte IP adresu střídače nebo komunikačního modulu a nastavte jí DHCP rezervaci.
2. Otevřete **Nastavení → Zařízení a služby → Přidat integraci → SolaX Power**.
3. Zadejte IP adresu. Pokud se zobrazí výběr modelu, zvolte přesné označení ze štítku nebo aplikace.
4. Po dokončení otevřete zařízení a zkontrolujte, které senzory skutečně přibývají a jaká mají znaménka.

Typicky uvidíte výkon jednotlivých FV vstupů, celkovou výrobu, import a export, spotřebu domu a údaje baterie. Ne každý střídač poskytuje všechny hodnoty. Chybějící spotřeba nebo přetok často znamená, že instalace nemá kompatibilní elektroměr, případně jej střídač nehlásí přes místní API.

## Energy dashboard

Do Energy dashboardu vybírejte energetické senzory v kWh, ne okamžitý výkon ve W. Dokumentace doporučuje senzor odběru ze sítě, dodávky do sítě a celkové výroby; u baterie přidejte nabitou a vybitou energii. U okamžitého výkonu baterie ověřte směr: pokud je kladný při nabíjení a záporný při vybíjení, v nastavení dashboardu zvolte obrácený směr.

Pokud potřebujete sečíst dva FV vstupy, vložte následující blok do `configuration.yaml` a nahraďte ID entit:

```yaml
template:
  - sensor:
      - name: "SolaX celkový FV výkon"
        unique_id: solax_total_pv_power
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: >-
          {{ states('sensor.solax_pv1_power') | float(0)
             + states('sensor.solax_pv2_power') | float(0) }}
```

Po uložení zkontrolujte konfiguraci a restartujte Home Assistant.

## Dva praktické scénáře

- Spusťte ohřev vody až tehdy, když přetok zůstane například deset minut nad bezpečnou rezervou. Použijte vlastní senzor exportu a přidejte podmínku, že spotřebič není právě v blokovaném režimu.
- Pošlete upozornění, když výroba za jasného dne dlouho zůstává nulová. Podmínku spojte s polohou slunce nebo předpovědí, aby upozornění nechodilo v noci.

## Soukromí, bezpečnost a chyby

Lokální provoz omezuje odesílání dat třetí straně, ale API střídače bývá uvnitř sítě chráněno jen omezeně. Nevystavujte jej do internetu, oddělte zařízení do důvěryhodné IoT sítě a povolte přístup pouze Home Assistantu. Nastavení ochranných parametrů ponechte instalatérovi.

Když přidání selže, zkuste IP adresu otevřít pouze z domácí sítě, ověřte Wi‑Fi signál a aktualizujte firmware podle pokynů SolaX. Při nulových nebo nesmyslných hodnotách zkontrolujte vybraný model a znaménka senzorů. Po změně DHCP adresy integraci překonfigurujte nebo obnovte původní rezervaci.

## Zdroje

- [Home Assistant: integrace SolaX Power](https://www.home-assistant.io/integrations/solax/)
- [SolaX Power: SolaXCloud a místní režim](https://kb.solaxpower.com/solution/detail/2c9fa414901535f80190bfb230b21c6e)

