---
title: "MCP Server v Home Assistantu: bezpečné nástroje pro AI"
seoTitle: "Home Assistant jako MCP server pro AI aplikace"
integrationName: "Model Context Protocol Server"
description: "Jak zpřístupnit vybrané nástroje Home Assistantu klientovi MCP a omezit oprávnění, entity i zápis."
cas: "12 minut čtení"
obtiznost: "Pokročilá"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/model-context-protocol-server-home-assistant.png"
obrazek_alt: "Home Assistant bezpečně poskytuje vybrané nástroje externímu AI asistentovi"
temata: ["MCP", "Umělá inteligence", "Bezpečnost", "Assist", "Nástroje"]
related: ["integrace/model-context-protocol-client-home-assistant", "integrace/openai-home-assistant", "integrace/ollama-home-assistant"]
translationKey: "integrations.model-context-protocol-server-home-assistant"
---

Integrace **Model Context Protocol Server** umožní externí AI aplikaci používat vybrané nástroje Home Assistantu přes otevřený protokol MCP. Klient pak může podle přidělených práv číst stav nebo ovládat domácnost. Nejde o běžnou integraci zařízení, ale o rozhraní s významným bezpečnostním dopadem.

## Volba nástrojů a nastavení

Přidejte integraci v **Nastavení → Zařízení a služby → Přidat integraci → Model Context Protocol Server**. Dostupné adresy najdete také v **Nastavení → Systém → AI**. Hlavní endpoint je `/api/mcp`; sada Device control je dostupná na `/api/mcp/assist`.

Sada **Device control** pracuje jen s entitami vystavenými hlasovým asistentům. Naproti tomu sada **Home Assistant** může nabídnout široké administrační funkce, včetně entit, historie, automatizací a konfigurace, a vyžaduje správce. Hlavní URL ve výchozím stavu může zahrnovat všechny sady, proto před připojením klienta zkontrolujte výběr. Zapněte režim pouze pro čtení, pokud klient nepotřebuje nic měnit.

Cloudový klient potřebuje bezpečný vzdálený přístup k Home Assistantu. Nevystavujte nechráněný port do internetu. Použijte podporované HTTPS řešení a samostatný účet s nejmenšími nutnými právy. Exponujte jen konkrétní entity, které má AI skutečně ovládat.

## Bezpečný první test

Začněte sadou Device control, jednou necitlivou entitou a požadavkem na přečtení stavu. Teprve potom zkuste vratnou akci, například rozsvícení testovací lampy. Administrační nástroje nepovolujte pouze kvůli pohodlí a neposílejte klientovi dlouhodobý token přes nedůvěryhodný kanál.

Pokud připojení selže, ověřte přesnou URL, HTTPS, autentizaci a dosažitelnost z klienta. Chybějící zařízení bývá důsledkem nastavení expozice pro Assist. Tento článek je založen na dokumentaci; bezpečnost konkrétního nasazení musí posoudit jeho správce.

## Zdroje

- [Home Assistant: MCP Server](https://www.home-assistant.io/integrations/mcp_server/)
- [Home Assistant: interní rozhraní LLM a MCP](https://developers.home-assistant.io/docs/core/llm/)
- [Model Context Protocol: bezpečnost](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)
