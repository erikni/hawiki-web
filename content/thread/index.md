---
type: hub
title: "Thread v Home Assistantu"
seoTitle: "Thread v Home Assistantu: síť, border router a Matter"
description: "Zjistěte, co je Thread, proč potřebuje border router, jak souvisí s Matter a co zkontrolovat před přidáním zařízení."
kontrola_zdroju: "2026-12-18"
translationKey: "thread.index"
---

## Thread je síťová technologie

Thread je úsporná bezdrátová síť založená na IPv6. Zařízení mohou vytvářet mesh, ve kterém napájené uzly předávají zprávy dál a bateriová zařízení mohou většinu času spát. Thread určuje, jak se data přenesou; neurčuje však sám o sobě, jaké funkce má světlo, zámek nebo senzor.

Proto **Thread není totéž co Matter**. Matter je aplikační standard, který může používat Thread, Wi‑Fi nebo Ethernet. Existují také Thread zařízení, která Matter nepoužívají. Před nákupem vždy zkontrolujte obě označení.

## K čemu slouží Thread border router

Thread border router propojuje Thread síť s běžnou domácí IP sítí. Není to totéž co proprietární brána překládající jeden protokol do druhého. Funkci border routeru může poskytovat podporovaný chytrý reproduktor, router nebo Home Assistant s vhodným rádiem a softwarem.

Home Assistant může Thread sítě zobrazit a spravovat jejich přihlašovací údaje. Samotná integrace Thread ale nenahradí rádio ani border router. Více zařízení v domácnosti navíc nemusí automaticky znamenat jednu společnou Thread síť: různí poskytovatelé mohou vytvořit sítě s odlišnými přihlašovacími údaji.

## Co potřebujete pro Matter over Thread

Pro zařízení Matter over Thread potřebujete funkční Matter integraci, Matter Server, telefon s doprovodnou aplikací a dostupný Thread border router. Home Assistant musí znát údaje sítě, do které má zařízení přidat. Protokol používá IPv6 i místní objevování, takže nevhodně nastavená izolace, VLAN nebo filtrování multicastu může párování zkomplikovat.

Matter zařízení přes Wi‑Fi Thread border router nepotřebuje. Naopak samotné Thread rádio bez Matter Serveru nestačí k ovládání Matter zařízení.

## Jak začít

Otevřete **Nastavení → Připojení → Thread** a zjistěte, zda už Home Assistant vidí Thread sítě a border routery. Pokud chcete vytvořit border router s Connect ZBT‑2 nebo jiným podporovaným rádiem, postupujte podle dokumentace přesného zařízení a OpenThread Border Router. Rádio nastavené pro Zigbee obvykle nemůžete současně použít pro Thread.

Při problémech nejprve ověřte, zda je zvolená správná Thread síť, zda je border router dostupný ve stejné domácí síti a zda Home Assistant používá funkční IPv6. Teprve potom zařízení opakovaně resetujte a párujte.

## Zdroje

- [Home Assistant: Thread](https://www.home-assistant.io/integrations/thread/)
- [Thread Group: co je Thread](https://threadgroup.org/what-is-thread/overview)
