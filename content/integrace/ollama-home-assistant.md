---
title: "Ollama v Home Assistantu: místní AI, Assist a bezpečné ovládání"
seoTitle: "Ollama a Home Assistant: lokální LLM pro Assist a AI úlohy"
integrationName: "Ollama"
description: "Jak připojit místní Ollama server, vytvořit conversation agent a AI task, zvolit model, omezit entity a řešit výkon."
cas: "18 minut čtení"
obtiznost: "Pokročilé"
kontrola_zdroju: "2026-12-01"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/ollama-home-assistant.png"
obrazek_alt: "Místní AI server v domácí síti bezpečně propojený s vybranými zařízeními Home Assistantu"
temata: ["Ollama", "Lokální AI", "Assist", "Conversation agent", "Soukromí"]
related: ["ai/ollama-instalace-modely-hardware", "ai/home-assistant-ai-moznosti", "ai/mistni-modely-vlastni-ai-server"]
translationKey: "integrations.ollama-home-assistant"
---

Integrace **Ollama** připojí Home Assistant k serveru s místními jazykovými modely. Může vytvořit conversation agent pro Assist a AI task pro strukturované výstupy nebo popis obrazu podporovaným modelem. Po prvotním stažení modelu mohou běžné požadavky zůstat v domácí síti.

„Místní“ neznamená automaticky rychlé ani bezchybné. Výkon závisí na procesoru, GPU, paměti, modelu a velikosti kontextu. Menší modely dělají více chyb, zejména při ovládání zařízení.

## Instalace serveru a připojení

1. Nainstalujte Ollama na Linux, macOS nebo Windows podle [oficiálního návodu](https://ollama.com/download).
2. Nastavte, aby naslouchala na adrese dostupné z Home Assistantu. Port `11434` nevystavujte do internetu.
3. Firewall omezte na důvěryhodnou LAN nebo konkrétní IP Home Assistantu. Pokud před serverem používáte autentizační proxy, připravte API klíč.
4. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Ollama**.
5. Zadejte například `http://192.168.1.10:11434` a případný API klíč.

Po přidání integrace ještě nevznikne agent. Na kartě Ollama zvolte **Add conversation agent** nebo **Add AI task**, pojmenujte jej a vyberte model. Pokud model na serveru není, Home Assistant jej při uložení stáhne; velký model může zabrat mnoho času i místa.

## Conversation agent a ovládání zařízení

Agent pro chat nepotřebuje žádné nástroje. Pro ovládání zvolte sadu **Device control** a model s podporou tools. Agent dosáhne jen na entity vystavené pro Assist. Vystavte minimum: běžná světla, bezpečné scény a informační senzory. Nevystavujte zámky, alarm, garážová vrata ani kritické topení, dokud přesně neznáte rizika.

Volba **Home Assistant** v AI tools může poskytnout širší přístup a funguje jen pro administrátory, nikoli pro hlasové satelity. Používejte ji jen při vědomém testování.

Kontextové okno zahrnuje instrukce, historii i popis entit. Výchozí hodnota je 8192 tokenů, minimum 2048. Větší kontext spotřebuje více paměti. `Keep alive` určuje, jak dlouho model zůstane v paměti; `-1` jej drží načtený, `0` jej po odpovědi uvolní.

## Příklad 1: dotaz přes automatizaci

Nejdřív zjistěte ID conversation entity. Následující blok vložte do YAML editoru automatizace a nahraďte `agent_id`.

```yaml
alias: Ollama – večerní souhrn domácnosti
triggers:
  - trigger: time
    at: "21:00:00"
conditions: []
actions:
  - action: conversation.process
    data:
      agent_id: conversation.ollama_chat
      text: >-
        Stručně připomeň, že je večer. Nevymýšlej stav zařízení
        a neprováděj žádné akce.
    response_variable: odpoved
  - action: persistent_notification.create
    data:
      title: "Večerní připomenutí"
      message: "{{ odpoved.response.speech.plain.speech }}"
mode: single
```

Struktura odpovědi se může měnit podle platformy; nejdřív příklad spusťte v Nástrojích pro vývojáře a zkontrolujte výsledek.

## Příklad 2: bezpečné volání vystaveného skriptu

Vytvořte skript `script.vecerni_scena` s přesně omezenými akcemi a vystavte jej Assist. Potom agentovi řekněte například „Spusť večerní scénu“. Skript je bezpečnější než vystavení mnoha jednotlivých entit, protože jeho obsah určujete vy. Pro hlasové ovládání nastavte agenta v **Nastavení → Hlasoví asistenti**.

## Výkon a troubleshooting

- **Nelze se připojit:** ověřte URL, port, firewall a že Ollama neposlouchá jen na `127.0.0.1`.
- **Model se nezobrazuje:** zkontrolujte spojení a seznam modelů na serveru; při prvním uložení může probíhat stahování.
- **Odpověď je pomalá:** použijte menší model, kratší historii a kontext nebo rychlejší hardware.
- **Agent neovládá zařízení:** model musí umět tools, musí být vybraná sada Device control a entity musí být vystavené Assist.
- **Agent ovládá špatně:** omezte entity a pokyny, použijte přesně pojmenované skripty nebo ovládání vypněte.
- **Nedostatek paměti:** snižte kontext, zvolte menší kvantizovaný model a upravte keep alive.

Ollama chrání soukromí jen tehdy, když server, model i síť spravujete bezpečně. Logy mohou obsahovat dotazy a stavy domácnosti. Server nepublikujte bez autentizace a aktualizací.

## Zdroje

- [Home Assistant: integrace Ollama](https://www.home-assistant.io/integrations/ollama/)
- [Ollama: dokumentace](https://docs.ollama.com/)
- [Ollama: modely s podporou tools](https://ollama.com/search?c=tools)
- [Home Assistant: vystavení entit Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/)
- [Home Assistant: AI tasks](https://www.home-assistant.io/integrations/ai_task/)
