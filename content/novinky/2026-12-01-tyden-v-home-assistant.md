---
title: "Týden v Home Assistant: přesnější žaluzie a opravy ESPHome"
description: "Přehled za 24.–30. listopadu 2026: beta Home Assistant 2026.12, přesnější naklápění žaluzií, ESPHome 2026.11.1 a prověřené změny Shelly, UniFi a MCP."
cas: "4 minuty"
obtiznost: "Přehled"
kontrola_zdroju: "2026-12-01"
stav: "Ověřeno podle oficiálních zdrojů"
translationKey: "news.week-2026-12-01"
temata: [Home Assistant, Novinky, Beta, ESPHome, Shelly, UniFi, MCP]
obrazek: "/assets/images/novinky-2026-12-01.png"
obrazek_alt: "Ilustrace chytré domácnosti s naklopenými žaluziemi, místní řídicí jednotkou a dvěma vývojovými deskami při aktualizaci"
---
## Prosincová verze se ukázala v betě

Přehled za 24.–30. listopadu 2026 navazuje na [poslední vydaný přehled](/novinky/2026-11-18-tyden-v-home-assistant/). Home Assistant v tomto týdnu nevydal novou stabilní verzi, ale zpřístupnil betu 2026.12. Do 30. listopadu dospěla k verzi **2026.12.0b3**. Je určena k testování před plánovaným stabilním vydáním, ne k bezstarostné aktualizaci běžné domácnosti.

Jedna z praktických změn řeší naklápění lamel žaluzií. Dosud Home Assistant obvykle předpokládal, že hodnota 0 znamená zavřeno a 100 otevřeno. U žaluzií s otočením lamel o 180 stupňů ale mohou být oba konce stupnice zavřené a nejvíce otevřená poloha leží uprostřed. Integrace budou moci nově popsat otevřenou polohu, jednu či dvě zavřené polohy i krajní úhly. Akce, scény a později také rozhraní či hlasoví asistenti tak mohou reagovat podle skutečné mechaniky konkrétní žaluzie. Pokud integrace nové údaje neposkytne, dosavadní chování se nezmění.

## UniFi, Shelly a MCP: zatím jen náhled změn

Beta seskupuje entity pravidel firewallu UniFi Network pod samostatné podřízené zařízení pro každé pravidlo. Přehled zařízení by díky tomu měl být čitelnější. U Shelly se v betě aktualizovala knihovna `aioshelly`, zlepšila se volba síťové adresy pro CoIoT a obnovení nastavení termostatu po změně režimu nebo požadované teploty. Tyto položky však patří k Home Assistant 2026.12 beta, nikoli k aktuální stabilní verzi.

Pro připojení klientů MCP přes OAuth 2 přibyla podpora PKCE a resource indicator. Jde hlavně o bezpečnější a přesnější přihlašovací tok pro klienty, kteří se propojují s MCP serverem Home Assistant. V kontrolovaných vydáních jsme naopak nenašli samostatnou novinku pro modely OpenAI či Gemini.

## ESPHome 2026.11.1 opravuje aktualizace i hlas

ESPHome vydalo 25. listopadu opravnou verzi **2026.11.1**. U ESP8266 odmítne webovou OTA aktualizaci, pokud se při přenosu ztratí část souboru, místo aby neúplný firmware zapsalo. Na ESP32 s ESP-IDF prodlužuje hlídací čas během TLS navázání spojení a u ESP8266 nechává při ukládání nastavení do flash paměti povolená přerušení. Oprava hlasového asistenta správně dokončí odpověď zastavenou ještě před začátkem přehrávání.

Verze také opravuje několik situací kolem `esp32_hosted`, například zamrznutí SDIO se starším firmwarem koprocesoru. Aktualizace je proto nejzajímavější pro uživatele listopadové řady ESPHome, zejména pokud používají OTA, hlas nebo oddělený síťový koprocesor. Před aktualizací je stále vhodné přečíst změny základní verze 2026.11.0, protože obsahovala i úpravy konfigurace a chování automatizací.

## Co jsme v týdnu nedoložili

V kontrolovaných oficiálních zdrojích nepřibyla nová stabilní verze Home Assistant Core ani Home Assistant OS a nebylo oznámeno nové partnerství Works with Home Assistant. Shelly 2.2.2 je v changelogu stále označené jako nevydaná beta, proto jeho položky nepovažujeme za stabilní firmware. Změny byly ověřeny podle dokumentace a poznámek k vydání, nikoli fyzickým testem zařízení.

## Zdroje

- [Home Assistant Core 2026.12.0b3](https://github.com/home-assistant/core/releases/tag/2026.12.0b3)
- [Home Assistant Contributors – význam naklopení žaluzií](https://contributors.home-assistant.io/blog/2026/11/25/cover-tilt-position/)
- [Home Assistant – verze a kanály vydání](https://contributors.home-assistant.io/releases/reference/versions/)
- [ESPHome 2026.11 – poznámky k vydání a oprava 2026.11.1](https://esphome.io/blog/2026/11/18/esphome-2026-11/)
- [ESPHome 2026.11.1 na GitHubu](https://github.com/esphome/esphome/releases/tag/2026.11.1)
- [Shelly – changelog firmwaru Gen2+](https://shelly-api-docs.shelly.cloud/gen2/changelog/)
- [Home Assistant – integrace UniFi Network](https://www.home-assistant.io/integrations/unifi/)
- [Home Assistant – Works with Home Assistant](https://www.home-assistant.io/blog/categories/works-with-home-assistant)
- [Home Assistant OS – vydání](https://github.com/home-assistant/operating-system/releases)
