---
type: hub
title: "Wi‑Fi v Home Assistantu"
seoTitle: "Wi‑Fi v Home Assistantu: zařízení, síť a místní ovládání"
description: "Pochopte roli Wi‑Fi v Home Assistantu, rozdíl mezi domácí sítí a internetem a co ověřit u chytrých zařízení."
kontrola_zdroju: "2026-12-18"
translationKey: "wifi.index"
---

## Wi‑Fi je spojení, ne způsob ovládání

Wi‑Fi připojuje Home Assistant, telefon a chytrá zařízení do domácí sítě. Samotné logo Wi‑Fi ale neříká, zda zařízení komunikuje místně, nebo přes cloud výrobce. O tom rozhoduje konkrétní integrace a firmware zařízení. Dva výrobky připojené ke stejnému routeru proto mohou při výpadku internetu fungovat rozdílně.

Home Assistant může být k síti připojen přes Ethernet nebo Wi‑Fi. Pro stálý server je obvykle vhodnější kabel, pokud jej můžete použít: spojení není závislé na kvalitě rádiového signálu v místě instalace. Wi‑Fi je však užitečná pro zařízení, která kabelové připojení nenabízejí.

## 2,4 GHz a 5 GHz

Mnoho chytrých zásuvek, světel a senzorů používá pouze pásmo 2,4 GHz. Telefon může být během párování v jiné části společné domácí sítě, ale požadavky výrobků se liší. Pokud přidání selhává, ověřte podporované pásmo, název sítě, heslo a pokyny výrobce. Dočasné vypnutí bezpečnostních funkcí routeru nepoužívejte jako první řešení.

Wi‑Fi, Zigbee a Thread mohou používat blízké rádiové pásmo. To automaticky neznamená problém, ale při výpadcích pomůže zkontrolovat umístění přístupových bodů, rádiových adaptérů a vytížené kanály.

## Místní síť není internet

Když vypadne internet, router a domácí Wi‑Fi mohou dál fungovat. Místní integrace pak mohou pokračovat v komunikaci, zatímco cloudové služby zůstanou nedostupné. Naopak vypnutý router přeruší i místní spojení mezi Home Assistantem a Wi‑Fi zařízeními.

Před nákupem si v dokumentaci integrace ověřte její třídu připojení a podporované funkce. Označení „lokální“ neznamená, že výrobek nikdy nepotřebuje účet, aplikaci nebo internet pro první nastavení a aktualizace.

## Praktický začátek a diagnostika

V Home Assistantu otevřete **Nastavení → Systém → Síť** a zkontrolujte používané rozhraní. U zařízení ověřte v routeru, že dostalo adresu a je dostupné ze stejné domácí sítě. Při problémech nejprve rozlište tři stavy: nefunguje internet, nefunguje Wi‑Fi, nebo není dostupné pouze jedno zařízení.

U složitějších sítí s VLAN musí být správně povolené směrování a objevovací provoz, který daná integrace používá. Pro začátečníka je při prvním přidání zařízení nejjednodušší běžná domácí síť bez izolace klientů.

## Zdroje

- [Home Assistant: nastavení sítě](https://www.home-assistant.io/docs/configuration/network/)
- [Home Assistant: typy komunikace integrací](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
