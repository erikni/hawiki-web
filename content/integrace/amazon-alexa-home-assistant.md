---
title: "Amazon Alexa v Home Assistantu: hlasové ovládání domácnosti"
seoTitle: "Amazon Alexa a Home Assistant: bezpečné propojení zařízení"
integrationName: "Amazon Alexa"
description: "Zpřístupněte vybraná zařízení Home Assistantu Alexe přes Home Assistant Cloud nebo ručně vytvořenou Alexa Smart Home Skill."
cas: "12 minut čtení"
obtiznost: "Střední až vyšší"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/amazon-alexa-home-assistant.png"
obrazek_alt: "Hlasový asistent Alexa ovládající vybraná zařízení Home Assistantu přes zabezpečené cloudové spojení"
temata: ["Amazon Alexa", "Hlasové ovládání", "Home Assistant Cloud", "Smart Home Skill", "Soukromí"]
related: ["integrace/home-assistant-cloud-home-assistant", "integrace/alexa-devices-home-assistant", "integrace/google-gemini-home-assistant"]
translationKey: "integrations.amazon-alexa-home-assistant"
---

Integrace **Amazon Alexa** zpřístupní vybraná zařízení z Home Assistantu hlasovému asistentovi Alexa. Je to opačný směr než integrace Alexa Devices, která do Home Assistantu přidává podporovaná zařízení Echo. Zde říkáte Alexe například „zapni lampu“ a povel se vrátí k odpovídající entitě v Home Assistantu.

## Nejjednodušší cesta přes Home Assistant Cloud

Pro většinu domácností je vhodný placený Home Assistant Cloud od Nabu Casa. Po zkušebním období nevyžaduje vlastní doménu, certifikát, přesměrování portů ani účet AWS. V **Nastavení → Home Assistant Cloud → Alexa** zapněte propojení, přihlaste účet Amazon a zvolte, které entity chcete vystavit.

Nevystavujte automaticky vše. Začněte světly, zásuvkami a scénami, které lze bezpečně spustit omylem. Zámky, garážová vrata, alarm a citlivé senzory vyžadují zvláštní rozvahu, správný PIN tam, kde jej platforma podporuje, a omezení oprávnění.

## Ruční možnosti

Dokumentace Home Assistantu popisuje Alexa Smart Home Skill, Custom Skill, Flash Briefing a Emulated Hue. Ruční Smart Home Skill potřebuje účet Amazon Developer, účet AWS, funkci Lambda a bezpečně dostupnou instanci Home Assistantu. Vlastní skill a briefing vyžadují veřejné HTTPS na portu 443. Jde o pokročilé nastavení s průběžnou správou certifikátů, oprávnění a cloudových služeb; nepouštějte se do něj jen kvůli úspoře předplatného bez znalosti síťové bezpečnosti.

Po propojení spusťte v aplikaci Alexa vyhledání zařízení. Srozumitelné a unikátní názvy omezí záměny mezi místnostmi.

## Scénáře a řešení potíží

- Vystavte scénu „večer“, která upraví několik světel najednou, místo jednotlivých technických entit.
- Hlasový povel pro zásuvku použijte jen u spotřebiče, jehož vzdálené zapnutí je bezpečné.

Když Alexa zařízení nenajde, ověřte jeho vystavení, podporovanou doménu, propojení účtu a následné znovunačtení zařízení. Duplicity obvykle vzniknou, když stejné zařízení zpřístupňuje Home Assistant i původní skill výrobce. Zvolte jednu cestu. Příkazy procházejí cloudem Amazonu a podle zvolené metody také Nabu Casa nebo vlastní AWS infrastrukturou; seznam vystavených entit pravidelně kontrolujte.

## Zdroje

- [Home Assistant: integrace Amazon Alexa](https://www.home-assistant.io/integrations/alexa/)
- [Amazon: Alexa Smart Home Skill API](https://developer.amazon.com/en-US/docs/alexa/smarthome/understand-the-smart-home-skill-api.html)
