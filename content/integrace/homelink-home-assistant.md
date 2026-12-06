---
title: "HomeLink v Home Assistantu: tlačítka z auta jako spouštěče"
seoTitle: "HomeLink a Home Assistant: automatizace z automobilu"
integrationName: "HomeLink"
description: "Propojení účtu Gentex HomeLink a využití tlačítek ve vozidle jako spouštěčů automatizací Home Assistantu."
cas: "8 minut čtení"
obtiznost: "Snadná"
kontrola_zdroju: "2026-12-06"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/homelink-home-assistant.png"
obrazek_alt: "Řidič používá tlačítko ve vozidle ke spuštění chytré domácnosti"
temata: ["HomeLink", "Automobil", "Automatizace", "Cloud"]
related: ["integrace/dacia-home-assistant", "integrace/tesla-fleet-home-assistant", "integrace/skoda-home-assistant"]
translationKey: "integrations.homelink-home-assistant"
---

Integrace **HomeLink** propojuje Home Assistant se zařízeními dostupnými v aplikaci HomeLink od Gentexu. Její hlavní přínos není sledování auta, ale použití naprogramovaných tlačítek HomeLink jako spouštěčů automatizací. Stiskem ve vozidle tak můžete například rozsvítit příjezdovou cestu nebo přepnout dům do režimu příjezdu.

## Co je potřeba a jak integraci přidat

Potřebujete kompatibilní zařízení HomeLink nastavené v oficiální aplikaci a účet, ke kterému je přiřazené. Otevřete **Nastavení → Zařízení a služby → Přidat integraci → HomeLink**. Home Assistant vás přesměruje k přihlášení a souhlasu; heslo proto nezadáváte přímo do Home Assistantu. Po návratu se zařízení účtu přidají automaticky.

Tlačítka se zobrazují jako spouštěče zařízení. Novou automatizaci proto vytvořte v uživatelském rozhraní: jako spouštěč vyberte zařízení HomeLink a konkrétní tlačítko, potom přidejte akce. Identifikátory zařízení jsou pro každou instalaci jiné, a proto není přenosný obecný blok YAML.

Pro příjezdovou automatizaci je rozumné zapnout venkovní světlo jen po západu slunce a na omezenou dobu. Otevírání vrat nebo odemykání spojte s další podmínkou a nejdřív ověřte, co se stane při opakovaném stisku. HomeLink zde neposkytuje polohu, palivo ani další telemetrii vozidla.

## Cloud, bezpečnost a chyby

Integrace používá cloudové push zprávy. Fungování proto závisí na internetu a službě HomeLink. Tlačítko, které spouští citlivou akci, chraňte stejně jako dálkový ovladač; nedávejte mu bez další kontroly oprávnění k nebezpečným nebo nevratným úkonům.

Když zařízení chybí, nejdřív je zkontrolujte v aplikaci HomeLink a ověřte správný účet. Po změně přístupu může být nutné integraci znovu autorizovat. Tento návod vychází z dokumentace a nebyl ověřen ve všech modelech vozidel.

## Zdroje

- [Home Assistant: integrace HomeLink](https://www.home-assistant.io/integrations/gentex_homelink/)
- [HomeLink: kompatibilita a podpora](https://www.homelink.com/)
