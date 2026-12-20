---
title: "Jak vyřešit rušení Zigbee sítě"
seoTitle: "Rušení Zigbee a Wi-Fi: kanály, umístění a náprava"
description: "Praktický postup pro výpadky Zigbee: oddalte koordinátor, zkontrolujte Wi-Fi kanál a změny dělejte po jednom kroku."
cas: "5 minut čtení"
obtiznost: "Mírně pokročilý"
kontrola_zdroju: "2026-12-20"
stav: "Podle dokumentace"
sourceType: "official-docs"
temata: ["Zigbee", "Wi-Fi", "Rušení", "ZHA", "Zigbee2MQTT"]
obrazek: "/assets/images/zigbee-ruseni.png"
obrazek_alt: "Oddělení Zigbee koordinátoru od Wi-Fi routeru a počítače pro omezení rádiového rušení."
translationKey: "zigbee.interference"
---

## Proč se Zigbee může rušit

Zigbee v chytré domácnosti nejčastěji používá pásmo 2,4 GHz. Ve stejném prostoru pracuje Wi‑Fi, Bluetooth i některá další elektronika. Problém proto nemusí být v senzoru: koordinátor může být příliš blízko Wi‑Fi routeru, USB 3.0 portu, disku nebo počítače.

Typickým projevem jsou nepravidelné výpadky, pomalé reakce nebo zařízení, která se na vzdálenějším místě občas odpojí. Stejné příznaky ale způsobí i slabá baterie nebo chybějící router v mesh síti. Než změníte kanály, zjistěte, zda vypadává jedno zařízení, jedna část domu, nebo celá síť.

## Začněte umístěním koordinátoru

USB koordinátor připojte přes kvalitní prodlužovací kabel a oddalte jej od počítače, USB 3.0 zařízení a Wi‑Fi přístupového bodu. Neschovávejte ho do kovové skříně ani těsně za velký spotřebič. U síťového koordinátoru je vhodnější stabilní Ethernet než Wi‑Fi spojení, protože k rádiovému rušení by se jinak mohla přidat nestabilita přenosu k Home Assistantu.

Po změně umístění sledujte síť několik běžných cyklů. Bateriový senzor se nemusí ozvat hned. Pokud problém zůstává jen ve vzdálené části domu, doplňte vhodný trvale napájený Zigbee router.

## Zkontrolujte překryv s Wi-Fi

Zigbee a Wi‑Fi kanály mají jiné číslování. Nelze tedy jednoduše nastavit stejné číslo a očekávat, že se vyhnou. Home Assistant pro dobrou kompatibilitu uvádí Zigbee kanály 15, 20 nebo 25; konkrétní volbu ale přizpůsobte okolním Wi‑Fi sítím a podpoře zařízení.

Nejdřív je obvykle bezpečnější upravit kanál 2,4GHz Wi‑Fi. Změna Zigbee kanálu může vyžadovat, aby se některá zařízení znovu připojila, a starší nebo nestandardní výrobky ji nemusí zvládnout bez nového párování. Před změnou si proto ověřte postup pro ZHA nebo Zigbee2MQTT a mějte aktuální zálohu.

## Postupujte po jednom kroku

1. Vyměňte baterii u problémového zařízení a ověřte napájené routery.
2. Oddalte koordinátor od zdrojů rušení.
3. Sledujte, zda se problém týká konkrétního místa.
4. Podle potřeby doplňte router mezi koordinátor a vzdálená zařízení.
5. Až nakonec plánujte změnu Wi‑Fi nebo Zigbee kanálu.

Nedělejte několik zásadních změn současně. Jinak nepoznáte, co pomohlo, a můžete si přidat další potíž. Sílu signálu a mapu berte jako vodítko; rozhodující je spolehlivá funkce zařízení.

## Zdroje

- [Home Assistant: ZHA – interference and channel guidance](https://www.home-assistant.io/integrations/zha/)
- [Home Assistant Connect ZBT-2: avoiding interference](https://connectzbt2.home-assistant.io/)
- [Zigbee2MQTT: Improve network range and stability](https://www.zigbee2mqtt.io/guide/faq/)
