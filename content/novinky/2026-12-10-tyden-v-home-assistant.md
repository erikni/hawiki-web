---
title: "Týden v Home Assistant: opravná verze a otevřený e-paper"
description: "Přehled za 3.–9. prosince 2026: Home Assistant 2026.12.1, opravy pro šablonové žaluzie a lokální AI a nový domov otevřeného standardu OpenDisplay."
cas: "4 minuty"
obtiznost: "Přehled"
kontrola_zdroju: "2026-12-10"
stav: "Ověřeno podle oficiálních zdrojů"
translationKey: "news.week-2026-12-10"
temata: [Home Assistant, Novinky, Aktualizace, AI, OpenDisplay, E-paper, Bluetooth]
obrazek: "/assets/images/novinky-2026-12-10.png"
obrazek_alt: "Ilustrace místní chytré domácnosti s e-paper displejem a symbolem bezpečné aktualizace"
---
## První opravy pro prosincovou verzi

Přehled za 3.–9. prosince 2026 navazuje na [minulé vydání](/novinky/2026-12-01-tyden-v-home-assistant/). Hlavní Home Assistant 2026.12 vyšel už 2. prosince, tedy těsně před sledovaným obdobím. Dne 7. prosince následovala opravná verze **2026.12.1**. Její seznam změn je užitečný hlavně pro domácnosti, které na prosincovou řadu přešly hned.

Patch například obnovuje volby naklopení u šablonových žaluzií, vrací chybějící ovladače SwitchBot Cloud a opravuje obnovu relací iCloud odmítnutých během nastavení. U médií ze Shelly se nově správně zobrazuje logo složek. Oprava pro lokální konverzační modely přes `llama.cpp` zpracuje všechny části volání nástrojů přicházející v jednom streamovaném bloku. Prakticky to snižuje riziko, že místní AI asistent přehlédne část požadované akce. Jde o opravy chyb, ne o novou generaci modelu.

## Co přinesla verze 2026.12 do domácnosti

Prosincová verze tvoří pro patch důležitý kontext. Přidala jednotnější spouštěče pro jednoduchý, dvojitý i vícenásobný stisk podporovaných tlačítek. Uživatel tak nemusí u každé značky hledat jinak pojmenované události; podpora ale závisí na konkrétní integraci. Hlasové satelity s ESPHome dostaly seznam časovačů, který lze zobrazit na kartě a ovládat z automatizací. Rozšířily se také nástroje pro AI asistenty a MCP klienty, které mohou správcům pomáhat přidávat integrace nebo organizovat místnosti a štítky. Taková oprávnění je vhodné dávat jen důvěryhodnému administrátorskému asistentovi; pro běžné ovládání stačí omezená sada nástrojů.

## OpenDisplay má nový dlouhodobý domov

Open Home Foundation 3. prosince převzala otevřený standard **OpenDisplay** od jeho autorů. Standard umožňuje různým e-paper displejům a aplikacím používat společný způsob komunikace místo samostatného uzavřeného řešení pro každou značku. Home Assistant už má vestavěnou integraci, která umí přes Bluetooth Low Energy posílat na podporovaný displej obrázky z automatizací a skriptů.

Pro domácnost je zajímavá velmi nízká spotřeba e-paperu a čitelnost bez trvale svítící obrazovky. Displej může ukazovat počasí, připomínku léků nebo stav domácnosti. Potřebuje však Bluetooth adaptér s aktivním připojením nebo kompatibilní ESPHome Bluetooth proxy. Shelly Bluetooth proxy pro tento účel nestačí, protože aktivní BLE spojení nepodporuje.

## Co jsme v týdnu prověřili

V kontrolovaných zdrojích jsme pro 3.–9. prosince nedoložili novou stabilní verzi Home Assistant OS či ESPHome, stabilní firmware Shelly, novou funkci integrace UniFi ani nové partnerství Works with Home Assistant. UniFi zveřejnilo vlastní aktualizace produktů, ty ale samy o sobě nedokládají novou podporu v Home Assistantu.

## Zdroje

- [Home Assistant 2026.12 – poznámky k vydání](https://www.home-assistant.io/blog/2026/12/02/release-202612/)
- [Home Assistant Core 2026.12.1 – vydání na GitHubu](https://github.com/home-assistant/core/releases/tag/2026.12.1)
- [Open Home Foundation – A new home for OpenDisplay](https://www.openhomefoundation.org/blog/a-new-home-for-opendisplay/)
- [Home Assistant – integrace OpenDisplay](https://www.home-assistant.io/integrations/opendisplay/)
- [OpenDisplay – dokumentace protokolu](https://www.opendisplay.org/protocol/index.html)
- [Shelly – changelog firmwaru Gen2+](https://shelly-api-docs.shelly.cloud/gen2/changelog/)
- [Home Assistant – Works with Home Assistant](https://www.home-assistant.io/blog/categories/works-with-home-assistant/)
- [Home Assistant OS – vydání](https://github.com/home-assistant/operating-system/releases)

