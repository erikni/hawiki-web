---
title: "MCP Client v Home Assistantu: externí nástroje pro Assist"
seoTitle: "MCP Client a Home Assistant: nástroje dalších služeb"
integrationName: "Model Context Protocol Client"
description: "Připojení síťového MCP serveru k Home Assistantu, OAuth, podporované transporty a bezpečné povolení nástrojů agentovi."
cas: "11 minut čtení"
obtiznost: "Pokročilá"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/model-context-protocol-client-home-assistant.png"
obrazek_alt: "Home Assistant připojuje hlasového agenta k externím nástrojům přes MCP"
temata: ["MCP", "Assist", "Umělá inteligence", "OAuth", "Nástroje"]
related: ["integrace/model-context-protocol-server-home-assistant", "integrace/openai-home-assistant", "integrace/ollama-home-assistant"]
translationKey: "integrations.model-context-protocol-client-home-assistant"
---

Integrace **Model Context Protocol Client** připojí Home Assistant k síťovému MCP serveru. Jeho nástroje potom může používat podporovaný AI konverzační agent, například pro práci s poznámkami, projekty nebo vyhledáváním. Home Assistant je v tomto případě klient; neovládá tím sám externí službu bez vašeho výslovného povolení nástrojů.

## Předpoklady a přidání

Potřebujete AI agenta podporujícího nástroje a URL serveru dosažitelnou z Home Assistantu. Podporován je Streamable HTTP a starší SSE. Server pouze pro příkazovou řádku přes stdio nelze spustit přímo; musí jej zpřístupnit síťový proxy server. Pokud služba vyžaduje přihlášení, MCP podporuje OAuth a Home Assistant uloží klientské údaje jako Application Credentials.

V **Nastavení → Zařízení a služby** zvolte **Přidat integraci → Model Context Protocol Client**, vložte přesnou MCP URL a dokončete případné přihlášení. Potom otevřete nastavení svého konverzačního agenta a v části AI tools ručně povolte sadu nového serveru. Bez tohoto kroku ji agent nepoužije.

Home Assistant načítá seznam nástrojů a obnovuje jej přibližně po 30 minutách. Integrace podporuje MCP tools, nikoli prompts, resources, sampling ani notifications. Při výběru serveru proto ověřte, že nabízí právě nástroje a správný síťový endpoint.

## Bezpečnost a potíže

Každý povolený nástroj rozšiřuje, co může model číst nebo měnit. Připojujte jen důvěryhodné servery, používejte OAuth a nejmenší rozsah oprávnění a nejprve testujte na vratných úlohách. Lokální server nevystavujte veřejně bez autentizace a HTTPS.

Chyba o chybějící capability Tools obvykle znamená nesprávnou URL nebo server bez nástrojů. Pokud agent nástroje nevidí, ověřte jejich povolení v jeho nastavení a vyčkejte na obnovení seznamu. Návod vychází z dokumentace, nikoli z bezpečnostního auditu konkrétního serveru.

## Zdroje

- [Home Assistant: MCP Client](https://www.home-assistant.io/integrations/mcp/)
- [Model Context Protocol: přehled architektury](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol: autorizace](https://modelcontextprotocol.io/specification/latest/basic/authorization)
