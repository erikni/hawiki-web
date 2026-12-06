---
title: "Solar-Log v Home Assistantu: místní monitoring fotovoltaiky"
seoTitle: "Solar-Log a Home Assistant: výroba a spotřeba přes JSON"
integrationName: "Solar-Log"
description: "Připojte monitor Solar-Log přes místní JSON rozhraní a sledujte výkon, výrobu a spotřebu bez cloudu."
cas: "12 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/solar-log-home-assistant.png"
obrazek_alt: "Monitor fotovoltaiky Solar-Log poskytující místní data o výrobě a spotřebě Home Assistantu"
temata: ["Solar-Log", "Fotovoltaika", "JSON", "Spotřeba", "Lokální síť"]
related: ["integrace/solaredge-home-assistant", "integrace/solax-power-home-assistant", "integrace/solaredge-modbus-home-assistant"]
translationKey: "integrations.solar-log-home-assistant"
---

Integrace **Solar-Log** čte otevřené JSON rozhraní monitorů Solar-Log v místní síti. Podle dokumentace má fungovat se zařízeními s firmwarem 3.x. Zobrazuje celkový AC a DC výkon, napětí, denní až celkovou výrobu a při zapojeném měření také spotřebu. Některé hodnoty, například účinnost nebo dostupný výkon, dopočítává použitá knihovna.

Nejbezpečnější je nastavit heslo běžného uživatele. Otevřené JSON rozhraní bez hesla poskytuje jen omezená data a jeho ponechání bez ochrany výrobce i Home Assistant nedoporučují. V Solar-Logu otevřete **Configuration → System → Access control**, povolte rozhraní a zapněte ochranu heslem.

V Home Assistantu přidejte **Solar-Log**, zadejte název, IP adresu nebo URL a potvrďte, že máte uživatelské heslo. Integrace standardně zkouší `http://solar-log`, ale pevná IP adresa s DHCP rezervací bývá spolehlivější.

## Scénáře

- Spusťte bezpečně ovladatelnou zátěž, když vypočtený dostupný výkon zůstane několik minut nad prahem.
- Upozorněte, když se čas poslední aktualizace zastaví nebo je výroba v očekávanou dobu nulová.

```yaml
alias: Solar-Log – data se neaktualizují
triggers:
  - trigger: state
    entity_id: sensor.solar_log_last_update
    for: "00:30:00"
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Solar-Log"
      message: "Monitor nejméně 30 minut neposlal novou aktualizaci."
mode: single
```

Nahraďte ID entity. Pro Energy dashboard vybírejte kumulativní kWh senzory, ne výkon ve W; ověřte, že jejich stavová třída odpovídá požadavkům dashboardu.

Pokud se zařízení nepřipojí, otevřete jeho adresu z počítače ve stejné síti a ověřte firmware, heslo a JSON rozhraní. Při chybějících senzorech zkontrolujte, zda jste při nastavení uvedli heslo. Monitor nevystavujte do internetu a přístup omezte na Home Assistant.

## Zdroje

- [Home Assistant: integrace Solar-Log](https://www.home-assistant.io/integrations/solarlog/)
- [Solar-Log: produktová dokumentace](https://www.solar-log.com/en/support/downloads/)

