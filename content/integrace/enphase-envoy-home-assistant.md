---
title: "Enphase Envoy v Home Assistantu: místní data z fotovoltaiky"
seoTitle: "Enphase Envoy a Home Assistant: lokální monitoring fotovoltaiky"
integrationName: "Enphase Envoy"
description: "Připojte IQ Gateway nebo Envoy lokálně k Home Assistantu a sledujte výrobu, spotřebu, síť i baterii podle vybavení instalace."
cas: "11 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/enphase-envoy-home-assistant.png"
obrazek_alt: "Dům s fotovoltaikou a místním propojením Enphase IQ Gateway s Home Assistantem"
temata: ["Enphase Envoy", "Fotovoltaika", "Lokální data", "Energy dashboard", "Baterie"]
related: ["integrace/fronius-home-assistant", "integrace/solaredge-home-assistant", "integrace/solax-power-home-assistant"]
translationKey: "integrations.enphase-envoy-home-assistant"
---

Integrace **Enphase Envoy** připojuje Home Assistant přímo k zařízení IQ Gateway nebo staršímu Envoy v místní síti. Hodí se pro průběžný dohled nad fotovoltaikou bez posílání každého dotazu přes cloud. Rozsah dat ale určuje konkrétní zapojení: základní systém ukáže výrobu, instalace s měřicími transformátory může přidat spotřebu domu, tok do sítě a další údaje.

## Co připravit a jak integraci přidat

Brána musí být zprovozněná instalatérem, připojená do stejné IPv4 sítě a dostupná z Home Assistantu. Home Assistant nepodporuje firmware starší než 3.9, protože neposkytuje potřebné rozhraní REST. V routeru je rozumné nastavit bráně stálou adresu pomocí rezervace DHCP.

Otevřete **Nastavení → Zařízení a služby**. Nalezené zařízení Enphase potvrďte, nebo zvolte **Přidat integraci → Enphase Envoy** a zadejte jeho adresu. U firmwaru 7 a novějšího se používá autorizační token od Enphase. Home Assistant jej obvykle získá z přihlašovacích údajů Enphase; účet s vícefaktorovým ověřením může vyžadovat ruční vložení tokenu. Token platí jeden rok, proto po pozdější chybě přihlášení zkontrolujte jeho obnovu.

## Jaká data dostanete

Podle instalace vzniknou senzory výroby, spotřeby domu, importu a exportu sítě, stavu baterií, generátoru nebo systému Enpower. Ne každá brána poskytuje všechny entity. Chybějící senzor proto nejprve porovnejte s fyzickým měřením a konfigurací v aplikaci Enphase; samotná integrace nepřidá měřicí transformátor, který v rozvaděči není.

Kumulativní energii v kWh můžete vybrat v **Nastavení → Přehledy → Energie**. Předem několik dní sledujte, zda se hodnota zvyšuje správným směrem a po restartu se nenuluje.

- Upozornění na neobvykle nízkou výrobu nastavte až po porovnání s počasím a roční dobou.
- Automatizaci přebytků spusťte jen z vhodného senzoru toku do sítě a přidejte časovou prodlevu, aby mrak nezpůsoboval rychlé zapínání spotřebiče.

## Soukromí a řešení potíží

Běžné odečty probíhají v místní síti, ale novější autentizace může potřebovat účet Enphase k získání tokenu. Přihlašovací údaje neukládejte do veřejného YAML ani repozitáře. Integrace slouží především k monitoringu; nepočítejte automaticky s řízením baterie nebo střídače.

Když zařízení není nalezeno, ověřte jeho IPv4 adresu, dosažitelnost ze sítě Home Assistantu a oddělení VLAN. Nulová spotřeba často znamená chybějící nebo nesprávně nastavené měřicí transformátory. Po aktualizaci firmwaru zkontrolujte protokol integrace a případně obnovte token, místo opakovaného zadávání náhodných údajů.

## Zdroje

- [Home Assistant: integrace Enphase Envoy](https://www.home-assistant.io/integrations/enphase_envoy/)
- [Enphase: dokumentace IQ Gateway](https://enphase.com/installers/resources/documentation)
