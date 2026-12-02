---
title: "Škoda v Home Assistantu: stav auta, baterie a nabíjení"
seoTitle: "Škoda a Home Assistant: MyŠkoda API a monitoring auta"
integrationName: "Škoda"
description: "Připojte vůz přes oficiální MyŠkoda API, sledujte baterii, dojezd a nabíjení a vytvořte bezpečné notifikace."
cas: "15 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-02"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/skoda-home-assistant.png"
obrazek_alt: "Evropský automobil připojený přes zabezpečené cloudové API k přehledu v Home Assistantu"
temata: ["Škoda", "MyŠkoda", "Automobil", "Nabíjení", "Notifikace"]
related: ["integrace/tesla-fleet-home-assistant", "navody/prehled-spotreby-elektriny", "pomoc/vypadek-internetu"]
translationKey: "integrations.skoda-home-assistant"
---

Integrace **Škoda** přenáší do Home Assistantu stav vozu dostupný přes oficiální veřejné API MyŠkoda. Umí zobrazit například nájezd, palivo nebo baterii, dojezd, nabíjecí výkon a stav klimatizace. Je cloudová a aktuálně pouze pro čtení: nabíjení, klimatizaci ani zámky z Home Assistantu neovládá.

Výhodou je jednoduché a výrobcem podporované přihlášení pomocí API klíče pro konkrétní VIN. Nevýhodou je závislost na internetu, platných službách Škoda Connect a limitu požadavků.

## Požadavky

- vůz registrovaný v účtu MyŠkoda s aktivními službami Škoda Connect;
- aplikace MyŠkoda a přístup do části **Profil → Smart Home**;
- API klíč vytvořený zvlášť pro každý vůz;
- sedmnáctimístné VIN vozidla.

Dostupné senzory závisí na modelu, pohonu, výbavě a aktivních službách. Spalovací vůz může nabídnout palivo, elektrický vůz stav baterie a nabíjení. Po skončení předplacené služby mohou odpovídající entity zmizet.

## Přidání vozu

1. Ověřte v aplikaci MyŠkoda, že se vůz správně aktualizuje.
2. Otevřete **Profil → Smart Home** a vytvořte API klíč. Ihned jej zkopírujte; později se znovu nezobrazí.
3. Připravte si 17 znaků VIN.
4. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → Škoda**.
5. Vložte VIN a API klíč. Pro další vůz vytvořte samostatný klíč a přidejte další instanci integrace.

Klíč neposílejte e-mailem ani nevkládejte do automatizací. Pokud jej odvoláte nebo vyprší, vytvořte nový a integraci znovu přidejte.

## Dostupné informace

Integrace může vytvořit senzory celkového nájezdu, paliva, stavu baterie, celkového a elektrického dojezdu, výkonu a stavu nabíjení, času do nabití, typu nabíjení, cílové teploty kabiny nebo zbývající doby klimatizace a pomocného topení.

Stav se načítá přibližně každých pět minut. API má limit na VIN. Dokumentace veřejného API aktuálně uvádí 20 požadavků za hodinu, ale rozhodující jsou vždy hlavičky odpovědi a hodnota se může změnit. Nevytvářejte zbytečné ruční aktualizace.

## Datový tok a ochrana údajů

Home Assistant posílá VIN a API klíč do veřejného rozhraní Škoda. Odpověď může obsahovat registrační značku, nájezd, energetický stav a další informace o používání vozidla. Kdo získá přístup k Home Assistantu nebo diagnostice, může z těchto dat odvodit citlivé údaje. Diagnostické senzory proto zapínejte jen tehdy, když je potřebujete.

API klíč je určen pro jedno vozidlo. Výhodou je možnost zrušit přístup pouze k danému VIN bez změny hesla k účtu. Klíč nepatří do YAML ani do veřejných logů. Po odebrání integrace jej můžete zrušit také v MyŠkoda.

Integrace dotazuje cloud, nikoli auto v místní síti. Když je vůz v podzemní garáži bez spojení, může cloud vracet poslední známý stav nebo dočasně neúplná data. Chybějící hodnota se nemá vykládat jako nula nebo vypnutá funkce.

## Jak číst senzory

Stav `charging_interrupted` znamená, že nabíjení skončilo neočekávaně; nemusí určit přesnou příčinu. Hodnota `connect_cable` vyzývá k připojení kabelu a `ready_for_charging` značí připravenost, nikoli nutně probíhající nabíjení. Stav a dostupné hodnoty si vždy ověřte u svého vozu.

Čas do plného nabití a dojezd jsou odhady. Nejsou vhodné jako jediná podmínka pro kritickou cestu. Pro upozornění kombinujte stav nabíjení, procento baterie a případně dostupnost domácí nabíječky.

Senzory klimatizace pouze popisují stav poskytovaný službou. Cílová teplota nemusí být dostupná u všech spalovacích vozů a údaj o pomocném topení nemusí dokazovat, že topení právě běží.

## Doporučený přehled

Na dashboard přidejte stav baterie nebo paliva, dojezd, stav a výkon nabíjení a čas do nabití. U spalovacího vozu použijte palivo a celkový dojezd, u elektromobilu stav baterie a elektrický dojezd. Nedostupné entity raději skryjte, než abyste je nahrazovali nulou.

Pro historii používejte dlouhodobé grafy s rozmyslem. Nájezd je kumulativní údaj, zatímco výkon nabíjení je okamžitá hodnota. Samotný výkon proto neříká, kolik energie se během relace skutečně nabilo.

## Příklad 1: přerušené nabíjení

Nahraďte senzor a notifikační službu skutečnými ID. Blok vložte do YAML editoru nové automatizace.

```yaml
alias: Škoda – nabíjení bylo přerušeno
triggers:
  - trigger: state
    entity_id: sensor.skoda_charging_state
    to: "charging_interrupted"
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Škoda"
      message: "Nabíjení vozu bylo neočekávaně přerušeno."
mode: single
```

## Příklad 2: upozornění na nízkou baterii doma

```yaml
alias: Škoda – nízká baterie doma
triggers:
  - trigger: numeric_state
    entity_id: sensor.skoda_battery_state_of_charge
    below: 25
conditions:
  - condition: state
    entity_id: person.jana
    state: "home"
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Škoda"
      message: "Baterie vozu klesla na {{ states('sensor.skoda_battery_state_of_charge') }} %."
mode: single
```

Podmínka přítomnosti osoby není totéž jako poloha vozu. Pokud potřebujete ověřit, že je doma opravdu automobil, přidejte vlastní spolehlivý senzor příjezdu nebo nabíječky.

## Potíže a omezení

- **Rate limit:** při chybě 429 počkejte na obnovení kvóty. Integrace se u existujícího záznamu pokusí načíst data znovu.
- **Entity nejsou dostupné:** ověřte internet, stav vozu v MyŠkoda a platnost služby Škoda Connect.
- **Klíč vypršel:** vytvořte nový v MyŠkoda a integraci odstraňte a znovu přidejte.
- **Chybí senzor:** funkce nemusí být podporovaná daným modelem, pohonem nebo výbavou.
- **Ovládání nefunguje:** nejde o chybu. Integrace je podle aktuální dokumentace pouze pro čtení.

Škoda je bezpečná volba pro přehledy a notifikace, protože používá oficiální B2C API a neposílá příkazy k vozidlu. Uživatel však musí počítat s cloudem, limity a proměnlivou dostupností podle služeb konkrétního auta.

Veřejné API Škoda už technicky popisuje i některé vzdálené operace, ale aktuální integrace Home Assistantu je nezpřístupňuje. Článek proto nepředkládá vlastní REST příkazy ani obcházení integrace. Rozsah Home Assistantu se může v budoucnu změnit; při aktualizaci článku je nutné znovu ověřit oficiální dokumentaci.

## Zdroje

- [Home Assistant: integrace Škoda](https://www.home-assistant.io/integrations/skoda/)
- [MyŠkoda Public API: dokumentace](https://public.api.connect.skoda-auto.cz/docs)
- [MyŠkoda Public API: rate limit](https://public.api.connect.skoda-auto.cz/problems/rate-limit-exceeded)
- [Škoda Connect](https://www.skoda-auto.com/connectivity/skoda-connect)

