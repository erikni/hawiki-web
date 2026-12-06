---
title: "Piper v Home Assistantu: místní převod textu na řeč"
seoTitle: "Piper a Home Assistant: lokální hlas bez cloudu"
integrationName: "Piper"
description: "Lokální syntéza řeči Piper přes Wyoming, výběr hlasu, použití v Assist a nároky na hardware."
cas: "10 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/piper-home-assistant.png"
obrazek_alt: "Domácí hlasový asistent převádí text na řeč v místní síti"
temata: ["Piper", "Assist", "Text na řeč", "Wyoming", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/ollama-home-assistant", "integrace/mqtt-home-assistant"]
translationKey: "integrations.piper-home-assistant"
---

**Piper** převádí text na mluvené slovo lokálně. V Home Assistantu jde o virtuální integraci poskytovanou protokolem Wyoming: server Piper může běžet jako doplněk nebo na jiném počítači v místní síti. Text nemusí odcházet do cloudové služby, což pomáhá soukromí i předvídatelnosti provozu.

## Instalace a přidání

V Home Assistant OS je nejjednodušší nainstalovat oficiální doplněk Piper, spustit jej a vybrat hlas. Wyoming služba se obvykle objeví automaticky v **Nastavení → Zařízení a služby**. Pokud běží jinde, přidejte integraci Wyoming Protocol ručně a zadejte hostitele a port serveru.

Piper potom vyberte jako převod textu na řeč v hlasové pipeline Assist. Hlasy mají různé jazyky a kvalitu; český text používejte s českým modelem. Vyšší kvalita zpravidla potřebuje více paměti a času. Na slabším hardwaru nejprve vyzkoušejte kratší věty a lehčí hlas.

Výstup lze posílat do hlasového satelitu nebo podporovaného přehrávače. Praktické použití zahrnuje oznámení otevřených dveří, dokončení pračky nebo shrnutí domácnosti. Nevkládejte do hlasitého oznámení citlivé údaje a počítejte s tím, kdo může reproduktor slyšet.

## Soukromí a chyby

Lokální syntéza neznamená automaticky lokální celý hlasový řetězec: rozpoznávání řeči nebo konverzační agent mohou být stále cloudové. Ověřte každou část pipeline zvlášť. Server Wyoming nevystavujte do internetu; omezte jej na důvěryhodnou síť.

Když hlas chybí, ověřte běh doplňku, stažený model a jazyk pipeline. Trhaný zvuk nebo dlouhé čekání obvykle ukazuje na nedostatek výkonu či pomalý přenos. Tento návod je založen na dokumentaci, nikoli na benchmarku všech zařízení.

## Zdroje

- [Home Assistant: Piper](https://www.home-assistant.io/integrations/piper/)
- [Home Assistant: Wyoming Protocol](https://www.home-assistant.io/integrations/wyoming/)
- [Piper: projekt a hlasové modely](https://github.com/rhasspy/piper)
