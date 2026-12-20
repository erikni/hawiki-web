---
title: "Jak funguje mesh síť ze Zigbee zařízení"
seoTitle: "Jak funguje Zigbee mesh síť a jak zlepšit její dosah"
description: "Koordinátor, routery a bateriová zařízení: zjistěte, jak Zigbee hledá cestu a jak síť rozumně rozšiřovat."
cas: "4 minuty čtení"
obtiznost: "Začátečník"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "Mesh", "ZHA", "Zigbee2MQTT"]
obrazek: "/assets/images/zigbee-mesh.png"
obrazek_alt: "Dům se Zigbee koordinátorem, routery a senzory propojenými do mesh sítě."
translationKey: "zigbee.mesh-network"
---

## Síť, která nemusí vést přímo

Zigbee mesh umožňuje, aby zpráva mezi senzorem a koordinátorem prošla přes další zařízení. Větší dům tak nemusíte pokrýt jediným silným vysílačem. Síť si hledá dostupnou cestu přes zařízení, která umějí zprávy předávat.

Základem je jeden **koordinátor**, který síť vytvoří. **Routery** rozšiřují dosah a předávají provoz. Bývají to zařízení napájená ze sítě, například chytré zásuvky nebo některé žárovky. **Koncová zařízení** jsou často na baterii a kvůli úspoře energie spí; zprávy ostatních obvykle nepřenášejí.

## Jak se vytváří cesta

Zařízení se při připojení stane součástí konkrétní Zigbee sítě. Routery udržují informace o sousedech a síť může při změně podmínek najít jinou cestu. Změna ale nemusí být okamžitá. Po přesunu zařízení nebo doplnění routeru dejte síti čas a ověřujte stav během běžného provozu.

Mapa v ZHA nebo Zigbee2MQTT je užitečná pomůcka, ne přesný živý plán všech budoucích zpráv. Zobrazené spojení a kvalita signálu se mohou měnit. Jedna nízká hodnota sama o sobě neznamená poruchu; důležité je, zda zařízení spolehlivě hlásí změny a přijímá příkazy.

## Jak síť rozšiřovat

Začněte koordinátorem umístěným mimo zdroje rušení. Do vzdálenějších částí domu přidávejte podporované napájené routery tak, aby mezi nimi nebyly velké mezery. Teprve potom párujte bateriové senzory na jejich cílových místech. Jeden router u koordinátoru nepomůže senzoru za několika silnými zdmi tolik jako rozumný řetězec zařízení po cestě.

Pozor na žárovky vypínané běžným nástěnným vypínačem. Po odpojení elektřiny přestanou fungovat i jako router a zařízení, která přes ně komunikovala, mohou dočasně ztratit cestu. Pro páteř sítě jsou proto často praktičtější zásuvky nebo jiné trvale napájené prvky.

## Co mesh nevyřeší

Mesh nenahradí vhodný kanál, kvalitní adaptér ani správné umístění koordinátoru. Kovové rozvaděče, železobeton, USB 3.0 a blízká Wi‑Fi mohou spojení zhoršit. Stejně tak nelze předpokládat, že každý napájený výrobek funguje jako router nebo že dobře předává zařízení jiné značky.

Při problémech nejprve sledujte, která zařízení vypadávají a co mají společné. Pak upravte umístění nebo doplňte router, nikoli celou síť najednou. Další kroky najdete v článku [Jak vyřešit rušení Zigbee sítě](/zigbee/ruseni-zigbee-site/).

## Zdroje

- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant: ZHA – network visualization](https://www.home-assistant.io/integrations/zha/)
- [Zigbee2MQTT: Zigbee network](https://www.zigbee2mqtt.io/advanced/zigbee/01_zigbee_network.html)
