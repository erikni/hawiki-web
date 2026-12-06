---
title: "SolarEdge v Home Assistantu: cloudová data a statistiky panelů"
seoTitle: "SolarEdge a Home Assistant: monitoring fotovoltaiky přes cloud"
integrationName: "SolarEdge"
description: "Připojte SolarEdge Monitoring API, sledujte výkon elektrárny a baterie a porovnávejte výrobu jednotlivých panelů."
cas: "13 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/solaredge-home-assistant.png"
obrazek_alt: "Fotovoltaická elektrárna odesílající cloudové statistiky do Home Assistantu"
temata: ["SolarEdge", "Fotovoltaika", "Monitoring API", "Baterie", "Statistiky panelů"]
related: ["integrace/solaredge-modbus-home-assistant", "integrace/solax-power-home-assistant", "integrace/solar-log-home-assistant"]
translationKey: "integrations.solaredge-home-assistant"
---

Integrace **SolarEdge** používá cloudový Monitoring Portal. Nabízí dvě samostatné funkce: senzory celé instalace přes Site ID a API klíč a podrobné statistiky jednotlivých střídačů, stringů a panelů přes přihlašovací údaje k portálu. Cloudová varianta se hodí pro dlouhodobý dohled; pro rychlá lokální data použijte samostatnou integraci SolarEdge Modbus.

## Co potřebujete

V Monitoring Portalu otevřete **Admin → Site Access → Access Control → API Access**, vygenerujte klíč a poznamenejte si Site ID. Pokud nabídku Admin nevidíte, musí přístup povolit instalatér nebo správce elektrárny. Pro statistiky panelů potřebujete také účet, který vidí kartu Layout.

V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → SolarEdge**. Můžete zapnout jen senzory instalace, jen modulové statistiky, nebo obě části současně.

Senzory instalace obvykle zahrnují aktuální výkon, dnešní a celkovou energii. U podporované baterie přibude stav nabití, výkon a denní nabitá či vybitá energie. Home Assistant aktualizuje site senzory po 15 minutách, aby zůstal pod limitem 300 požadavků denně. Modulová data za posledních sedm dní načítá dvakrát denně do dlouhodobých statistik; nejde o běžné entity s okamžitým stavem.

## Energy dashboard a scénáře

Do Energy dashboardu přidejte kumulativní výrobní senzor, který má jednotku kWh a správnou stavovou třídu. Bateriové údaje použijte jen tehdy, pokud je instalace skutečně poskytuje. Pro okamžité řízení spotřebičů není patnáctiminutové cloudové zpoždění ideální.

- Vytvořte upozornění, když denní výroba zůstane večer výrazně pod vlastní referencí. Zohledněte počasí a roční období.
- V kartě Statistics graph porovnejte denní přírůstky panelů na stejné střešní ploše. Dlouhodobě slabší modul může ukazovat na zastínění nebo závadu, ale diagnózu potvrďte s instalatérem.

Příklad karty vložte do YAML editoru dashboardu a nahraďte statistické identifikátory vybrané v **Nastavení → Nástroje → Statistiky**:

```yaml
type: statistics-graph
title: Denní výroba panelů
chart_type: line
period: day
days_to_show: 30
stat_types:
  - change
entities:
  - solaredge:NAHRADTE_ID_MODULU_1
  - solaredge:NAHRADTE_ID_MODULU_2
```

## Soukromí a řešení problémů

API klíč umožňuje čtení energetických dat; heslo k portálu je citlivější. Uložte je jen v Home Assistantu, používejte unikátní heslo a vícefaktorové přihlášení, pokud jej účet nabízí. Cloudová integrace přestane aktualizovat data při výpadku internetu nebo služby SolarEdge.

Chyba API obvykle znamená nesprávný klíč, Site ID nebo chybějící oprávnění. Prázdné statistiky panelů ověřte proti kartě Layout. Při překročení limitu nezkoušejte požadavky ve smyčce; vyčkejte na další aktualizační interval. SolarEdge a SolarEdge Modbus lze používat zároveň: cloud pro layout a historii, Modbus pro rychlé místní hodnoty.

## Zdroje

- [Home Assistant: integrace SolarEdge](https://www.home-assistant.io/integrations/solaredge/)
- [SolarEdge: Monitoring Server API](https://knowledge-center.solaredge.com/sites/kc/files/se_monitoring_api.pdf)

