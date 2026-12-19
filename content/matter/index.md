---
type: hub
title: "Matter v Home Assistantu"
seoTitle: "Matter v Home Assistantu: Wi‑Fi, Thread a multi-admin"
description: "Zjistěte, co Matter umí, co potřebujete pro Matter přes Wi‑Fi nebo Thread a jak zařízení přidat do Home Assistantu."
kontrola_zdroju: "2026-12-18"
translationKey: "matter.index"
---

## Matter je společný způsob ovládání

Matter je aplikační standard pro chytrou domácnost. Popisuje společné typy zařízení a povely, ale není samostatnou rádiovou sítí. Zařízení Matter může komunikovat přes **Wi‑Fi, Ethernet nebo Thread**. Proto je při nákupu důležité zkontrolovat nejen logo Matter, ale také použitou síť.

Home Assistant používá integraci Matter a samostatný Matter Server, který funguje jako řadič. Zařízení se přidávají do jeho takzvané fabric. Komunikace probíhá místně, ale výrobce může pro první nastavení, aktualizaci nebo zpřístupnění párovacího kódu vyžadovat vlastní aplikaci či účet.

## Matter přes Wi‑Fi a přes Thread

Zařízení **Matter over Wi‑Fi** používá domácí bezdrátovou síť a kvůli sobě nepotřebuje Thread border router. Mnoho výrobků používá pásmo 2,4 GHz; přesný požadavek ověřte v návodu.

Zařízení **Matter over Thread** potřebuje dostupnou Thread síť a border router, který ji propojí s domácí sítí. Telefon a Home Assistant musí mít při párování přístup ke správným údajům Thread sítě. Thread řeší přenos dat, zatímco Matter určuje ovládání zařízení.

## Co znamená multi-admin

Multi-admin umožňuje sdílet podporované Matter zařízení mezi více řídicími systémy. Zařízení už přidané například do Apple nebo Google domácnosti lze podle podporovaného postupu sdílet do vlastní fabric Home Assistantu. Nejde o přihlášení stejným původním QR kódem; existující platforma obvykle vytvoří nový párovací kód pro dalšího správce.

Podpora Matter nezaručuje všechny doplňkové funkce výrobku. Vlastní integrace může nabídnout více entit a nastavení. Před změnou proto porovnejte, které funkce potřebujete a zda je aktuální typ zařízení v Home Assistantu podporovaný.

## Jak začít a co zkontrolovat

V **Nastavení → Zařízení a služby** přidejte integraci Matter. Na Home Assistant OS může průvodce nainstalovat oficiální aplikaci Matter Server. Zařízení přidávejte pomocí aktuální doprovodné aplikace v telefonu a postupujte podle volby pro nové zařízení nebo sdílení z jiné platformy.

Když párování selže, zkontrolujte použitou síť, dostupnost IPv6 a mDNS, vzdálenost telefonu a u Thread zařízení také border router. Složitější VLAN, izolace klientů a filtrování multicastu mohou objevování přerušit.

## Zdroje

- [Home Assistant: Matter](https://www.home-assistant.io/integrations/matter/)
- [Connectivity Standards Alliance: Matter](https://csa-iot.org/all-solutions/matter/)
