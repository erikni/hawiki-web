---
title: "OpenAI v Home Assistantu: konverzace, úlohy a hlas"
seoTitle: "OpenAI a Home Assistant: AI agent, STT a TTS"
integrationName: "OpenAI"
description: "Nastavení OpenAI v Home Assistantu, placené API, limity nákladů, nástroje AI a ochrana chytré domácnosti."
cas: "12 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/openai-home-assistant.png"
obrazek_alt: "Hlasový AI asistent pracuje s vybranými zařízeními chytré domácnosti"
temata: ["OpenAI", "Assist", "Umělá inteligence", "Hlas", "Soukromí"]
related: ["integrace/model-context-protocol-server-home-assistant", "integrace/model-context-protocol-client-home-assistant", "integrace/piper-home-assistant"]
translationKey: "integrations.openai-home-assistant"
---

Integrace **OpenAI** přidává do Home Assistantu konverzační agenty, AI úlohy, převod řeči na text a textu na řeč. Používá oficiální OpenAI API, nikoli předplatné ChatGPT. Je třeba vytvořit API klíč, aktivovat fakturaci a nastavit limit spotřeby; ceny závisejí na zvoleném modelu a mohou se měnit.

## Přidání a oprávnění

V platformě OpenAI vytvořte samostatný API klíč pro Home Assistant a nastavte rozumný rozpočtový limit. Potom otevřete **Nastavení → Zařízení a služby → Přidat integraci → OpenAI** a klíč vložte. Integrace nepodporuje libovolné servery kompatibilní s OpenAI API; pro ně je potřeba jiná integrace.

U konverzačního agenta vyberte model, maximální počet tokenů a nástroje AI. Sada **Device control** vidí jen entity vystavené hlasovým asistentům. Širší sada **Home Assistant** poskytuje administrační možnosti a je určena pouze správcům. Začněte s několika necitlivými entitami a minimálními oprávněními.

Agenta lze přiřadit hlasové pipeline Assist. STT, konverzace a TTS jsou samostatné kroky a každý může mít vlastní model i náklady. Krátká systémová instrukce a omezená historie obvykle pomohou držet spotřebu pod kontrolou. U citlivých akcí nepovažujte odpověď modelu za potvrzení skutečného stavu; ověřte entitu nebo výsledek akce.

## Náklady, data a chyby

Požadavky opouštějí domácí síť a mohou obsahovat text, přepis hlasu nebo stav zpřístupněných entit. Nevystavujte zámky, alarmy, kamery a osobní údaje bez jasného důvodu. Ukládání požadavků je podle integrace ve výchozím nastavení vypnuté, přesto si projděte aktuální zásady OpenAI a vlastní nastavení.

Při chybě zkontrolujte fakturaci, limit, platnost klíče, dostupnost modelu a protokol Home Assistantu. Tento článek vychází z dokumentace a neověřuje konkrétní placený účet.

## Zdroje

- [Home Assistant: OpenAI](https://www.home-assistant.io/integrations/openai_conversation/)
- [OpenAI: API klíče](https://platform.openai.com/api-keys)
- [OpenAI: ceny API](https://openai.com/api/pricing/)
