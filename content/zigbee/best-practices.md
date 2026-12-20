---
title: "Zigbee best practices pro stabilní Home Assistant"
seoTitle: "Zigbee best practices: stabilní síť v Home Assistantu"
description: "Osvědčené zásady pro koordinátor, kanály, mesh, párování, pojmenování, zálohy a bezpečné změny Zigbee sítě."
cas: "5 minut čtení"
obtiznost: "Začátečník"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Zigbee2MQTT", "Mesh"]
obrazek: "/assets/images/zigbee-best-practices.png"
obrazek_alt: "Dobře rozmístěná Zigbee mesh síť v domě s koordinátorem, routery, senzory a zálohou."
translationKey: "zigbee.best-practices"
---

## Stabilita začíná před prvním senzorem

Dobrá Zigbee síť nevzniká množstvím opakovačů, ale několika promyšlenými rozhodnutími. Zvolte podporovaný koordinátor a jednu správu sítě – ZHA nebo Zigbee2MQTT. Koordinátor umístěte mimo Wi‑Fi router, počítač a USB 3.0 zařízení; USB rádio připojte přes kvalitní prodlužovací kabel.

Kanál sítě vyberte s ohledem na 2,4GHz Wi‑Fi. Home Assistant uvádí pro dobrou kompatibilitu Zigbee kanály 15, 20 nebo 25, ale vždy zohledněte okolí a zařízení. Pozdější změna může být pracná, proto je lepší ji promyslet před přidáním desítek výrobků.

## Postavte nejdřív páteř mesh

Do hlavních částí domácnosti rozmístěte trvale napájená zařízení, která jsou doloženými Zigbee routery. Až potom přidávejte bateriové senzory. Nespoléhejte na žárovku, kterou lidé vypínají běžným vypínačem; bez elektřiny nepředává ani provoz dalších zařízení.

Nové zařízení párujte pokud možno na místě budoucího použití. Před připojením k nové síti proveďte tovární reset podle návodu výrobce. Po přidání ověřte všechny potřebné funkce a teprve poté vytvářejte automatizace.

## Udržujte v síti pořádek

Zařízení pojmenovávejte podle místa a účelu, například „Chodba – pohyb“, nikoli podle náhodného označení výrobce. Přiřazujte je do oblastí a nemažte entity, kterým zatím nerozumíte. Nepoužívané entity lze zakázat, ale nejdřív ověřte, co představují.

Veďte si přehled o důležitých routerech a nevypínejte je bez důvodu. Když přestane reagovat jeden senzor, nezačínejte novým párováním celé sítě. Zkontrolujte baterii, poslední komunikaci, napájení routerů a možné [rušení Zigbee](/zigbee/ruseni-zigbee-site/).

## Změny dělejte bezpečně

Před aktualizací firmwaru koordinátoru, změnou kanálu nebo migrací vytvořte aktuální zálohu Home Assistantu a zjistěte možnosti zálohy Zigbee sítě ve svém řešení. Neprovádějte několik velkých změn současně. Po každé změně nechte síť běžet a ověřte důležitá zařízení.

Aktualizace mohou přidat podporu výrobků i opravy, ale u fungující domácnosti je plánujte. Přečtěte si poznámky k vydání, zálohujte a mějte čas na kontrolu. Produkční domácnost není vhodné místo pro náhodné experimenty těsně před odjezdem.

## Krátký kontrolní seznam

- jeden koordinátor a jedna služba pro jednu Zigbee síť;
- podporovaný adaptér se správným firmwarem;
- koordinátor dál od zdrojů rušení;
- trvale napájené routery rozmístěné po domě;
- zařízení resetovaná a párovaná na cílovém místě;
- srozumitelná jména, oblasti a ověřené funkce;
- záloha před zásadní změnou;
- řešení jednoho problému a jedné změny v jednom kroku.

## Zdroje

- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Zigbee2MQTT: Zigbee network](https://www.zigbee2mqtt.io/advanced/zigbee/01_zigbee_network.html)
- [Zigbee2MQTT: FAQ](https://www.zigbee2mqtt.io/guide/faq/)
