---
title: "Týden v Home Assistant: důležitá bezpečnostní oprava a nový domov WLED"
description: "Přehled za 11.–17. prosince 2026: nutná aktualizace Home Assistant 2026.12.2, WLED pod Open Home Foundation a ESPHome 2026.12.0 a 2026.12.1."
cas: "4 minuty"
obtiznost: "Přehled"
kontrola_zdroju: "2026-12-18"
stav: "Ověřeno podle oficiálních zdrojů"
translationKey: "news.week-2026-12-18"
temata: [Home Assistant, Novinky, Bezpečnost, WLED, ESPHome, Shelly, UniFi]
obrazek: "/assets/images/novinky-2026-12-18.png"
obrazek_alt: "Ilustrace chytré domácnosti při bezpečnostní aktualizaci, vývojové desky ESP a barevného LED pásku"
---
## Home Assistant 2026.12.2 opravuje kritickou chybu

Přehled za 11.–17. prosince 2026 navazuje na [poslední zveřejněné vydání](/novinky/2026-12-01-tyden-v-home-assistant/). Mezi oběma články zůstává časová mezera, protože další připravený přehled zatím nebyl zveřejněn.

Nejdůležitější zpráva týdne se týká bezpečnosti. Home Assistant doporučil co nejrychleji přejít na **Core 2026.12.2 nebo novější**. Verze nahrazuje knihovnu `orjson`, ve které výzkumníci zveřejnili kritické zranitelnosti. Podle oznámení nebyl nalezen důkaz, že by byly zneužity v některé instalaci Home Assistantu.

Uživatelé Home Assistant OS mohou v Nastavení otevřít nabídku se třemi tečkami a zvolit kontrolu aktualizací. U kontejnerové instalace je potřeba stáhnout obraz 2026.12.2. Nabu Casa zároveň preventivně vypnula vzdálený přístup Home Assistant Link pro verzi 2026.12.1 a starší; po aktualizaci se přístup obnoví. Toto doporučení vychází z oficiálního upozornění, nikoli z našeho testu napadení.

## WLED získalo ochranu Open Home Foundation

Tvůrce WLED Christian Schwinne daroval projekt **Open Home Foundation**. Oblíbený otevřený software pro řízení adresovatelných LED pásků tak získává dlouhodobé organizační zázemí a ochranu před tím, aby jej koupila firma a uzavřela. Autor zůstává vedoucím projektu a vývoj má pokračovat otevřeně.

Pro uživatele Home Assistantu se způsob připojení nemění. Oficiální integrace WLED nadále komunikuje místně přes síť a umí ovládat světla, segmenty, efekty, palety i uložené předvolby. Přesun pod nadaci tedy není nová funkce ani aktualizace firmwaru; je to především zpráva o budoucnosti projektu, na kterém řada domácností staví své osvětlení.

## ESPHome 2026.12 přináší velký základ a rychlou opravu

ESPHome vydalo 16. prosince stabilní verzi **2026.12.0** a ještě týž den také **2026.12.1**. Hlavní vydání přechází u ESP32 na ESP-IDF 6, zmenšuje paměťovou režii senzorů na ESP8266 a přidává například možnost uložit zdrojovou konfiguraci YAML přímo do firmwaru pro pozdější obnovu. Nové vrstvené rozhraní dovoluje zařízením předávat pakety přes UART, UDP nebo podporovaná rádia bez prostředníka v podobě Home Assistantu.

Opravná verze 2026.12.1 zpřísňuje ochranu webového streamu kamery před čtením z jiných webů, uzavírá spojení bez klíče po skončení párovacího okna a řeší několik chyb USB, Wi-Fi a Bluetooth. Před aktualizací vlastních zařízení je vhodné přečíst přehled změn a nejprve vyzkoušet jeden méně důležitý uzel. Závěry jsou ověřené z poznámek k vydání, nikoli fyzickým testem desek.

## Co se tento týden nepotvrdilo

Shelly má ve veřejném changelogu verzi 2.2.2 stále označenou jako nevydanou betu, proto její změny nepovažujeme za stabilní firmware. U UniFi byla 15. prosince představena služba UniFi Remote, ale v oficiálních zdrojích jsme nedoložili související novou funkci integrace Home Assistant. V týdnu jsme také nenašli nové stabilní vydání Home Assistant OS ani samostatnou novinku pro modely OpenAI či Gemini.

## Zdroje

- [Home Assistant – kritická bezpečnostní aktualizace 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update/)
- [Home Assistant Alerts – upozornění k orjson](https://alerts.home-assistant.io/alerts/orjson/)
- [Home Assistant Core – úplný changelog 2026.12](https://www.home-assistant.io/changelogs/core-2026.12/)
- [Open Home Foundation – budoucnost WLED](https://www.openhomefoundation.org/blog/2026/12/15/securing-a-bright-future-for-wled/)
- [Home Assistant – integrace WLED](https://www.home-assistant.io/integrations/wled/)
- [ESPHome 2026.12 – přehled vydání](https://esphome.io/blog/2026/12/16/esphome-2026-12/)
- [ESPHome 2026.12.0 – úplný changelog](https://esphome.io/changelog/2026.12.0/)
- [ESPHome 2026.12.1 na GitHubu](https://github.com/esphome/esphome/releases/tag/2026.12.1)
- [Shelly – changelog firmwaru Gen2+](https://shelly-api-docs.shelly.cloud/gen2/changelog/)
- [Ubiquiti – přehled oznámení](https://ui.com/whats-new)
- [Home Assistant OS – vydání](https://github.com/home-assistant/operating-system/releases)
