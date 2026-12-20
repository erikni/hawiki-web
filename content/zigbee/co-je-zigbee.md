---
title: "Co je Zigbee a proč se používá v chytré domácnosti"
seoTitle: "Co je Zigbee a jak funguje v Home Assistantu"
description: "Jednoduché vysvětlení Zigbee, rolí koordinátoru, routerů a koncových zařízení i toho, co potřebujete pro Home Assistant."
cas: "4 minuty čtení"
obtiznost: "Začátečník"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT"]
obrazek: "/assets/images/zigbee-co-je-zigbee.png"
obrazek_alt: "Chytrá domácnost, ve které koordinátor propojuje Zigbee zásuvky, světla a senzory."
translationKey: "zigbee.what-is-zigbee"
---

## Bezdrátová síť pro menší zařízení

Zigbee je způsob bezdrátové komunikace určený hlavně pro chytrou domácnost. Používají ho například senzory pohybu, tlačítka, zásuvky, žárovky nebo termostatické hlavice. Zařízení spolu komunikují v samostatné místní síti a běžně nepotřebují přímé připojení k domácí Wi‑Fi.

Pro Home Assistant je důležité, že ovládání může zůstat doma. K tomu potřebujete Zigbee koordinátor a software, který síť spravuje. Home Assistant nabízí integraci ZHA; druhou rozšířenou možností je samostatný Zigbee2MQTT. Samotné označení Zigbee ale nezaručuje, že každá funkce konkrétního výrobku bude v obou řešeních podporovaná.

## Tři role v jedné síti

Každá Zigbee síť má právě jeden **koordinátor**. Ten síť založí a je jejím vstupním bodem pro Home Assistant. Koordinátorem bývá USB nebo síťový adaptér.

**Routery** předávají zprávy dalších zařízení a pomáhají rozšiřovat dosah. Tuto roli často zastávají trvale napájené zásuvky nebo žárovky, ale není to pravidlo pro každý výrobek. **Koncová zařízení** komunikují přes koordinátor nebo router a obvykle nic dalšího nepřenášejí. Patří sem většina bateriových senzorů a tlačítek, která mohou kvůli úspoře energie část času spát.

Právě routery vytvářejí mesh síť: zařízení nemusí být všechna v přímém dosahu koordinátoru. Podrobněji to vysvětluje článek [Jak funguje Zigbee mesh](/zigbee/jak-funguje-zigbee-mesh/).

## Zigbee není totéž co Matter nebo Thread

Zigbee, Thread a Wi‑Fi popisují způsob komunikace, zatímco Matter je aplikační standard. Zigbee zařízení se proto nestane Matter zařízením jen výměnou adaptéru. Některé brány dokážou své Zigbee výrobky zpřístupnit jinému systému, ale děje se to prostřednictvím brány, ne změnou rádia v senzoru.

Zigbee pracuje nejčastěji v pásmu 2,4 GHz, kde funguje také Wi‑Fi a Bluetooth. Při špatném umístění koordinátoru nebo nevhodné volbě kanálů se mohou sítě rušit. Neznamená to, že Zigbee je nespolehlivé; návrh sítě a umístění rádia mají velký vliv.

## Co potřebujete pro Home Assistant

Pro vlastní Zigbee síť si připravte podporovaný koordinátor, zvolte ZHA nebo Zigbee2MQTT a začněte jedním kompatibilním zařízením. Před nákupem ověřte přesný model v dokumentaci zvoleného řešení, nikoli jen logo na krabici. Pokračovat můžete návodem [Jak Zigbee zprovoznit v Home Assistantu](/zigbee/jak-zprovoznit-zigbee-home-assistant/).

## Zdroje

- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Zigbee2MQTT: Zigbee network](https://www.zigbee2mqtt.io/advanced/zigbee/01_zigbee_network.html)
