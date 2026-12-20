---
title: "Jak funguje párování Zigbee zařízení v ZHA"
seoTitle: "Jak spárovat Zigbee zařízení v ZHA krok za krokem"
description: "Praktický postup párování přes ZHA, správné resetování zařízení a řešení situace, kdy Home Assistant nic nenajde."
cas: "5 minut čtení"
obtiznost: "Začátečník"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "ZHA", "Párování", "Integrace"]
obrazek: "/assets/images/zigbee-parovani-zha.png"
obrazek_alt: "Reset senzoru, jeho vyhledání koordinátorem a úspěšné přidání do Zigbee sítě."
translationKey: "zigbee.zha-pairing"
---

## Co se při párování děje

Párováním dovolíte novému zařízení vstoupit do vaší Zigbee sítě. ZHA na omezenou dobu povolí připojování a zařízení v režimu párování vyhledá síť. Po přidání Home Assistant zjistí jeho dostupné funkce a vytvoří zařízení a entity.

Zigbee zařízení může patřit jen do jedné sítě. Pokud bylo připojené k jiné bráně nebo ke staré instalaci, obvykle je nutné provést tovární reset. Přesný postup se liší: někde se drží tlačítko, jinde se několikrát zapne napájení. Použijte návod výrobce pro konkrétní model.

## Párování krok za krokem

1. Připravte zařízení na jeho cílovém místě a zkontrolujte baterii nebo napájení.
2. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Zigbee**.
3. Zvolte přidání zařízení. ZHA začne hledat zařízení, která se mohou připojit.
4. Resetujte zařízení a aktivujte režim párování podle návodu výrobce.
5. Po nalezení počkejte na dokončení dotazování. Zařízení pojmenujte a přiřaďte do oblasti.
6. Otevřete jeho entity a prakticky ověřte požadovanou funkci.

Párování blízko koordinátoru může pomoci u problematického výrobku, ale běžné zařízení je vhodné přidávat tam, kde bude fungovat. ZHA pak při připojení vidí skutečné okolní routery. Pokud je cílové místo mimo dosah, nejdřív rozšiřte [Zigbee mesh síť](/zigbee/jak-funguje-zigbee-mesh/).

## Když ZHA zařízení nenajde

Nejprve zopakujte tovární reset a ověřte, že indikace opravdu odpovídá režimu párování. Vyměňte baterii, případně zařízení na chvíli odpojte od napájení. Zkontrolujte také, že není stále připojené k původní bráně.

Pokud se zařízení objeví jen částečně, nechte dotazování doběhnout. Některé bateriové výrobky při přidávání usínají; podle dokumentace zařízení může pomoci je během procesu krátce probouzet. Nevytvářejte však univerzální sekvenci stisků – řiďte se návodem přesného modelu.

Při opakovaných potížích ověřte podporu modelu v ZHA a diagnostické údaje. Logo Zigbee neznamená automaticky podporu všech vlastností. ZHA používá také takzvané quirks, které upravují chování nestandardních zařízení. Aktualizace Home Assistantu proto může podporu změnit, ale není důvod aktualizovat bez zálohy uprostřed rozpracovaného párování.

## Po úspěšném přidání

Přejmenujte zařízení srozumitelně, přiřaďte oblast a vyzkoušejte změny stavu. Automatizaci stavte až poté, co je samotné zařízení stabilní. Při pozdějším odebrání použijte odstranění v ZHA a podle potřeby tovární reset, zejména pokud ho chcete připojit do jiné sítě.

## Zdroje

- [Home Assistant: ZHA](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant: Zigbee](https://www.home-assistant.io/connectivity/zigbee/)
- [ZHA Device Handlers: quirks documentation](https://github.com/zigpy/zha-device-handlers)
