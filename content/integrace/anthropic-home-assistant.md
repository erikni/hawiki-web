---
title: "Anthropic v Home Assistantu: Claude jako konverzační agent"
seoTitle: "Anthropic Claude a Home Assistant: nastavení AI asistenta"
integrationName: "Anthropic"
description: "Připojte placené API Anthropic, nastavte Claude jako agenta Assist a omezte zařízení, která smí AI číst a ovládat."
cas: "12 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/anthropic-home-assistant.png"
obrazek_alt: "Konverzační AI agent propojený s omezenou sadou zařízení chytré domácnosti"
temata: ["Anthropic", "Claude", "Assist", "Konverzační agent", "Soukromí"]
related: ["integrace/openai-home-assistant", "integrace/google-gemini-home-assistant", "integrace/ollama-home-assistant"]
translationKey: "integrations.anthropic-home-assistant"
---

Integrace **Anthropic** přidává do Home Assistantu konverzační agenty a entity AI task využívající modely Claude. Agent může odpovídat na otázky o domácnosti a po udělení oprávnění také ovládat zařízení. Požadavky se zpracovávají v cloudu Anthropic a API je placené odděleně od případného předplatného webové aplikace Claude.

## API klíč a nastavení

V portálu Anthropic vytvořte účet, povolte fakturaci a vygenerujte samostatný API klíč. Nastavte rozpočtový limit a sledujte spotřebu. Klíč nikam nekopírujte veřejně; při podezření na únik jej zrušte.

V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Anthropic**, vložte API klíč a dokončete průvodce. Potom v nastavení **Hlasoví asistenti** vytvořte nebo upravte pipeline Assist a zvolte agenta Anthropic. Model, maximální počet tokenů a další dostupné volby měňte podle potřeb a aktuální nabídky integrace; konkrétní názvy modelů se mohou časem měnit.

## Omezte přístup k domácnosti

Claude ovládá Home Assistant pomocí sady nástrojů Device control. Na stránce vystavených entit proto zpřístupněte jen zařízení, která AI skutečně potřebuje. Pro začátek stačí několik světel a bezpečných senzorů. Zámky, garážová vrata, alarm, sporák nebo topení s vysokými limity nejsou vhodné pro první pokusy.

Home Assistant nejprve zkouší vlastní větné spouštěče. Když se některý shoduje, odpoví bez odeslání požadavku agentovi. Přímé volání `conversation.process` a navazující odpověď se takto nechovají, proto testujte stejnou cestu, kterou budete skutečně používat.

- Agent může shrnout teploty a otevřená okna přirozenou větou.
- Povel „připrav obývací pokoj na film“ může pracovat s vystavenou scénou a světly; scénu nejprve otestujte ručně.

## Náklady, soukromí a potíže

Dotaz, kontext a potřebné stavy entit se odesílají Anthropic. Nevystavujte entity s citlivými názvy či hodnotami a nepoužívejte agenta jako jedinou bezpečnostní vrstvu. AI může odpověď špatně pochopit nebo nedokončit akci; kritické automatizace stavte na deterministických pravidlech Home Assistantu.

Při chybě nastavení ověřte platnost klíče, aktivní fakturaci a dostupnost zvoleného modelu. Zkrácená odpověď může souviset s limitem tokenů. Když agent tvrdí, že zařízení ovládá, ale nic se nestane, zkontrolujte vystavení entity, její doménu a protokol integrace. Náklady pravidelně kontrolujte v portálu Anthropic.

## Zdroje

- [Home Assistant: integrace Anthropic](https://www.home-assistant.io/integrations/anthropic/)
- [Anthropic: dokumentace Claude Platform](https://platform.claude.com/docs/en/home)
