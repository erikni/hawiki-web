---
title: "Jak vybrat správný Zigbee adaptér pro Home Assistant"
seoTitle: "Jak vybrat Zigbee koordinátor pro ZHA a Zigbee2MQTT"
description: "USB nebo Ethernet, ZHA nebo Zigbee2MQTT: podle čeho vybírat koordinátor a kterým zkratkám se vyhnout."
cas: "5 minut čtení"
obtiznost: "Začátečník"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT", "Hardware"]
obrazek: "/assets/images/zigbee-adapter-vyber.png"
obrazek_alt: "Porovnání Zigbee adaptéru připojeného přes USB a koordinátoru připojeného Ethernetem."
translationKey: "zigbee.choose-adapter"
---

## Adaptér je koordinátor vaší sítě

Zigbee adaptér připojený k Home Assistantu obvykle plní roli koordinátoru. Zakládá síť a propojuje ji se ZHA nebo Zigbee2MQTT. Výběr proto nezačínejte podle dosahu uvedeného v obchodě, ale podle podpory ve zvoleném softwaru, způsobu připojení a možnosti údržby.

Nejdřív se rozhodněte mezi [ZHA a Zigbee2MQTT](/zigbee/zha-vs-zigbee2mqtt/). Seznam podporovaných rádií není stejný a může vyžadovat konkrétní firmware. Kupujte přesný model a revizi, které dokumentace skutečně uvádí.

## USB, nebo síťové připojení

**USB koordinátor** je jednoduchý a má přímé spojení s počítačem Home Assistantu. Potřebuje kvalitní prodlužovací kabel, aby rádio nebylo u USB 3.0 portů, disku a kovové skříně. Při přesunu instalace musíte vyřešit i dostupnost stejného sériového zařízení.

**Síťový koordinátor** lze umístit tam, kde je lepší rádiový signál. Upřednostněte stabilní kabelový Ethernet. Zigbee2MQTT nedoporučuje sériové spojení přes Wi‑Fi kvůli možné nestabilitě přenosu. Ověřte také, zda zvolený síťový režim podporuje váš software a zda zařízení nezůstane závislé na nespolehlivém bezdrátovém spoji.

## Co ověřit před nákupem

- **Podpora:** přesný model adaptéru musí být v aktuální dokumentaci ZHA nebo Zigbee2MQTT.
- **Čip a firmware:** nestačí podobný název výrobku; důležitá je hardwarová revize a správný firmware.
- **Připojení:** zkontrolujte USB port, délku kabelu, Ethernet a napájení podle zvoleného typu.
- **Záloha a migrace:** zjistěte, jak vaše řešení zálohuje síť a zda podporuje přechod na jiné rádio.
- **Umístění:** koordinátor patří mimo Wi‑Fi router, USB 3.0 a velké kovové předměty.

Pro novou síť se ZHA Home Assistant doporučuje vlastní Connect ZBT-2. Není to však univerzální odpověď pro Zigbee2MQTT ani důvod měnit stabilně fungující koordinátor. Rozhodující je dokumentovaná podpora vašeho řešení a zařízení.

## Čemu se vyhnout

Nekupujte rádio jen proto, že uvádí současně Zigbee a Thread. Jedno rádio se běžně nemá používat pro obě sítě současně; takzvaný multiprotocol přidává složitost a Home Assistant ho pro tuto cestu nedoporučuje. Pro dvě rádiové sítě plánujte oddělené adaptéry.

Vyhněte se také předpokladu, že silnější anténa vyřeší vše. Zigbee komunikuje obousměrně a slabý bateriový senzor musí odpovědět. Spolehlivost vytváří vhodně umístěný koordinátor, rozumné kanály a [mesh síť s routery](/zigbee/jak-funguje-zigbee-mesh/).

## Zdroje

- [Home Assistant: ZHA – supported radio types](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Connect ZBT-2](https://www.home-assistant.io/connect/zbt-2/)
- [Zigbee2MQTT: Supported adapters](https://www.zigbee2mqtt.io/guide/adapters/)
- [Zigbee2MQTT: Adapter FAQ](https://www.zigbee2mqtt.io/guide/faq/)
