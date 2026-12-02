---
title: "Ecowitt v Home Assistantu: místní počasí, déšť a bazén"
seoTitle: "Ecowitt a Home Assistant: místní data z meteostanice"
integrationName: "Ecowitt"
description: "Praktický návod na Ecowitt: místní callback, brány GW1200/GW2000/GW3000, meteorologické senzory, bazén a automatizace."
cas: "16 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-01"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/ecowitt-home-assistant.png"
obrazek_alt: "Zahradní meteostanice, půdní a bazénový senzor posílající místní data do Home Assistantu"
temata: ["Ecowitt", "Meteostanice", "Lokální data", "Déšť", "Bazén"]
related: ["pomoc/vypadek-internetu", "navody/prehled-domacnosti", "pomoc/automatizace-nefunguje"]
translationKey: "integrations.ecowitt-home-assistant"
---

Integrace **Ecowitt** přijímá data z kompatibilní brány přímo v místní síti. Brána pravidelně odesílá měření na callback adresu Home Assistantu, takže pro běžný provoz není nutný cloud Ecowitt.

Aktuální oficiální dokumentace uvádí jako ověřené brány GW1200, GW2000 a GW3000 a senzory WH51, WH40, WH57 a WS90. Starší GW1100 se v současném seznamu nenachází. Pokud jej vlastníte, ověřte v jeho aktuálním firmwaru nabídku **Customized/DIY Upload**; nepovažujte jej za garantovanou volbu pro nový nákup.

## Požadavky a způsob komunikace

Brána i Home Assistant musí být vzájemně dosažitelné v místní síti. Ecowitt odesílá data přes HTTP a neumí callback přes HTTPS. To neznamená, že musíte zveřejnit Home Assistant do internetu: použijte jeho místní IP adresu a port zobrazený průvodcem integrace.

Zařízení lze k Wi‑Fi připojit přes aplikaci Ecowitt nebo vestavěný web na `192.168.4.1`; druhá cesta nevyžaduje cloudový účet. Konkrétní čidla se připojují k bráně rádiově a dostupné entity závisí na přijatých datech.

## Instalace krok za krokem

1. Nastavte bránu Ecowitt a ověřte její senzory.
2. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Ecowitt**.
3. Poznamenejte si zobrazené **Server IP/Host Name**, **Path** a **Port**.
4. V aplikaci Ecowitt otevřete zařízení → nastavení → **DIY Upload Servers → Customized**, nebo ve webu brány **Weather Services → Customized**.
5. Vyberte protokol **Ecowitt** a zadejte údaje z Home Assistantu. V mobilní aplikaci odstraňte první lomítko z cesty, protože aplikace je doplní sama.
6. Uložte a po prvním uploadu zkontrolujte vzniklé zařízení a entity.

Mohou se objevit teploty, vlhkost, tlak, vítr, UV, sluneční záření, déšť, půdní vlhkost, kvalita vzduchu, blesky, stav baterií a únik vody. Bazénový teploměr vytvoří teplotní senzor, pokud jej brána přijímá a posílá v podporovaném formátu.

## Příklad 1: upozornění na mráz

```yaml
alias: Ecowitt – varování před mrazem
triggers:
  - trigger: numeric_state
    entity_id: sensor.ecowitt_venkovni_teplota
    below: 1
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Riziko mrazu"
      message: "Venkovní teplota klesla pod 1 °C."
mode: single
```

Nahraďte ID skutečným senzorem. Hranice 1 °C poskytuje malou rezervu, ale není profesionální předpovědí mrazu.

## Příklad 2: bazén je dost teplý

```yaml
alias: Ecowitt – bazén je připravený
triggers:
  - trigger: numeric_state
    entity_id: sensor.ecowitt_bazen_teplota
    above: 24
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Teplota bazénu"
      message: "Voda v bazénu překročila 24 °C."
mode: single
```

## Síť, TLS a troubleshooting

- **Žádné entity:** ověřte callback cestu, port a interval uploadu v bráně.
- **404 na callbacku:** cesta musí odpovídat přesně; v aplikaci se první lomítko zadává jinak než ve webu.
- **HTTPS chyba:** Ecowitt neumí HTTPS callback. Použijte místní HTTP adresu nebo vhodně omezený reverzní proxy endpoint v LAN.
- **Data se zastavila:** zkontrolujte napájení brány, Wi‑Fi/Ethernet, baterie senzoru a firewall mezi VLAN.
- **Chybí jeden senzor:** ověřte, zda jej vidí samotná brána a zda je typ podporovaný integrací.
- **Nesprávné jednotky:** zkontrolujte nastavení jednotek brány a Home Assistantu; entity již mají vlastní device class.

Callback nevystavujte veřejně. Síťové pravidlo omezte na IP adresu brány. Integrace přijímá měření, ale neřídí kalibraci a firmware senzoru.

## Zdroje

- [Home Assistant: integrace Ecowitt](https://www.home-assistant.io/integrations/ecowitt/)
- [Ecowitt: produktová dokumentace](https://www.ecowitt.com/shop/goodsPage/1/49)
- [Ecowitt: podpora a manuály](https://www.ecowitt.com/shop/support)
- [Home Assistant: zabezpečení instalace](https://www.home-assistant.io/docs/configuration/securing/)
