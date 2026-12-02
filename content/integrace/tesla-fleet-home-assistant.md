---
title: "Tesla Fleet v Home Assistantu: přímé API, klíče a ovládání"
seoTitle: "Tesla Fleet a Home Assistant: nastavení oficiálního API"
integrationName: "Tesla Fleet"
description: "Jak připojit Tesla Fleet API k Home Assistantu, vytvořit aplikaci, hostovat veřejný klíč a bezpečně automatizovat nabíjení a navigaci."
cas: "20 minut čtení"
obtiznost: "Pokročilá"
kontrola_zdroju: "2026-12-02"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/tesla-fleet-home-assistant.png"
obrazek_alt: "Elektromobil Tesla propojený přes podepsané API příkazy a zabezpečený cloud s Home Assistantem"
temata: ["Tesla Fleet", "Fleet API", "Elektromobil", "OAuth", "Nabíjení"]
related: ["integrace/tessie-home-assistant", "navody/tesla-teslamate", "integrace/matter-home-assistant"]
translationKey: "integrations.tesla-fleet-home-assistant"
---

Integrace **Tesla Fleet** používá oficiální Tesla Fleet API a nepřidává prostřední službu typu Tessie. Umí načítat vozidla, energetická místa a Wall Connector a podle oprávnění také posílat příkazy. Nastavení je ale výrazně složitější: potřebujete vývojářskou aplikaci Tesla, vlastní doménu s HTTPS, OAuth údaje a veřejný klíč.

Fleet API je cloudová placená služba. Tesla poskytuje osobním a malým aplikacím měsíční kredit, ale požadavky nad jeho hodnotu mohou být účtovány. V portálu nastavte platební limit a sledujte spotřebu. Home Assistant standardně dotazuje bdělé vozidlo přibližně každých deset minut, aby se u běžného osobního použití držel v kreditu.

## Požadavky

- Tesla účet s ověřeným e-mailem;
- doména s platným certifikátem, na které zveřejníte veřejný klíč;
- Tesla Developer Application s Client ID a Client Secret;
- správně vybrané rozsahy Vehicle Information, Location, Commands a případně Energy Product;
- virtuální klíč u vozidel vyžadujících podepisování příkazů.

Čínský region podle dokumentace integrace podporovaný není. Model S a X vyrobené před rokem 2021 mají odlišné chování příkazů a spánku.

## Registrace aplikace Tesla

1. V Tesla Developer Dashboard vytvořte aplikaci a uveďte účel použití Home Assistant.
2. Povolte Authorization Code a Machine-to-Machine.
3. Jako redirect URI použijte `https://my.home-assistant.io/redirect/oauth`, případně vlastní `<HA_URL>/auth/external/callback`.
4. Vyberte jen potřebné rozsahy. Pro stav vozidla je nutné Vehicle Information, pro polohu Vehicle Location a pro ovládání Vehicle Commands.
5. Uložte Client ID a Client Secret do správce hesel.
6. Připravte doménu, na které bude dostupný soubor `/.well-known/appspecific/com.tesla.3p.public-key.pem`.

Privátní klíč nikdy nezveřejňujte. Veřejný klíč slouží k ověření domény a k instalaci virtuálního klíče do vozidla.

## Přidání do Home Assistantu

1. Otevřete **Nastavení → Zařízení a služby → Přidat integraci → Tesla Fleet**.
2. Vložte Client ID a Client Secret a přihlaste se k účtu Tesla.
3. Povolte požadované rozsahy a zkontrolujte region.
4. Zadejte doménu, na kterou nahrajete veřejný klíč zobrazený průvodcem.
5. Ověřte, že je soubor dostupný přes HTTPS na přesné cestě.
6. U každého novějšího vozidla nainstalujte virtuální klíč otevřením adresy `https://tesla.com/_ak/VAŠE_DOMÉNA` v telefonu s aplikací Tesla.

Home Assistant zpřístupní senzory baterie, dojezdu, nabíjení, teplot a polohy, klimatizaci, zámky, kryty, přepínače nabíjení a Sentry Mode. Energetická místa mohou poskytovat výkon solárů, sítě, domu a baterie; Wall Connector nabízí stav a výkon. Některé entity jsou záměrně ve výchozím stavu vypnuté.

## Jak fungují klíče a podepisování

Tesla používá několik různých údajů. Client ID a Client Secret identifikují vaši vývojářskou aplikaci. OAuth token představuje souhlas uživatele s vybranými rozsahy. Dvojice veřejného a privátního klíče slouží k podepisování příkazů, které novější vozidlo ověří před provedením.

Veřejný klíč musí být dostupný na doméně aplikace. Privátní klíč naopak nesmí opustit Home Assistant. Pokud jej omylem zveřejníte, vytvořte novou dvojici a starý virtuální klíč z vozidla odeberte. Samotné zrušení Client Secret nemusí odstranit klíč, který už je ve vozidle autorizovaný.

Příkaz může selhat i při správných klíčích: vozidlo může spát, být bez signálu, odmítnout operaci kvůli aktuálnímu stavu nebo nemusí danou funkci podporovat. Například nabíjení nelze spustit bez připojeného zdroje a některé příkazy vyžadují zaparkované vozidlo.

## Entity a bezpečný začátek

Po instalaci otevřete zařízení Tesla Fleet a nejprve zapněte pouze entity, které potřebujete. Běžně využijete stav baterie, dojezd, nabíjecí výkon, čas do nabití, polohu, vnitřní a venkovní teplotu. Ovládací entity mohou zahrnovat klimatizaci, nabíjení, zámky, kufry, okna a Sentry Mode.

Pro první automatizace volte čtení stavu, notifikace nebo navigaci. Automatické odemykání či bezklíčové řízení vyžaduje více nezávislých podmínek a pečlivé posouzení rizika. Home Assistant účet s přístupem k těmto entitám chraňte vícefaktorovým přihlášením.

## Účtování bez překvapení

Tesla rozlišuje kategorie požadavků, například data, příkazy a probuzení. Měsíční kredit nemusí pokrýt agresivní dotazování nebo mnoho vozidel. V Developer Dashboardu nastavte nízký billing limit, sledujte využití a změny cen. API požadavek s chybou klienta se může stále započítat; opakování neúspěšného příkazu ve smyčce je proto špatný postup.

Výchozí interval Home Assistantu je zvolen konzervativně. Vlastní kratší interval použijte jen s jasným důvodem a kontrolujte dopad na kredit i spánek. Energetické API má podle dokumentace odlišné účtování od vozidel.

## Příklad 1: navigace na příští schůzku

Vložte blok do YAML editoru automatizace. Nahraďte kalendář a `device_id` skutečnými hodnotami.

```yaml
alias: Tesla Fleet – navigace na příští schůzku
triggers:
  - trigger: calendar
    entity_id: calendar.osobni
    event: start
    offset: "-0:30:0"
conditions:
  - condition: template
    value_template: "{{ trigger.calendar_event.location | default('', true) != '' }}"
actions:
  - action: tesla_fleet.navigate_to_destination
    data:
      device_id: NAHRADTE_DEVICE_ID
      destination: "{{ trigger.calendar_event.location }}"
mode: single
```

## Příklad 2: upozornění na dokončené nabíjení

Nahraďte entity nabíjení, baterie a notifikace. Tato automatizace pouze čte stav, takže nevyžaduje příkaz k vozidlu.

```yaml
alias: Tesla Fleet – nabíjení dokončeno
triggers:
  - trigger: state
    entity_id: sensor.moje_tesla_charging
    from: "Charging"
conditions:
  - condition: numeric_state
    entity_id: sensor.moje_tesla_battery_level
    above: 79
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Tesla"
      message: "Nabíjení skončilo, baterie má {{ states('sensor.moje_tesla_battery_level') }} %."
mode: single
```

Skutečné hodnoty stavu se mohou lišit; před uložením je zkontrolujte v **Vývojářské nástroje → Stavy**.

## Bezpečnost, náklady a spánek

- Omezte rozsahy aplikace na funkce, které používáte. Přístup k poloze a příkazům je citlivý.
- Privátní klíč uchovávejte jen v Home Assistantu. Na web patří pouze veřejný klíč.
- Nastavte billing limit. Tesla účtuje úspěšné i některé neúspěšné požadavky podle kategorie API.
- Nezkracujte bez důvodu interval dotazování. Časté probouzení stojí peníze a spotřebovává energii vozidla.
- Starší Model S/X může integrace po nečinnosti přestat 15 minut dotazovat, aby auto usnulo.

Pokud nastavení selže, ověřte přesnou cestu veřejného klíče, platný certifikát, shodu domény s aplikací a nainstalovaný virtuální klíč. Některé dynamické domény může Tesla odmítnout bez zřetelné chyby.

Chybu rozdělte podle fáze. Pokud selže OAuth, zkontrolujte redirect URI a Client Secret. Pokud Home Assistant účet přidá, ale nevidí zařízení, ověřte region a rozsahy. Když fungují senzory, ale ne příkazy, hledejte problém ve virtuálním klíči, privátním klíči nebo stavu vozidla. Tím zabráníte zbytečnému opakování placených volání.

Tesla Fleet je vhodná pro uživatele, kteří chtějí oficiální přímou integraci a přijmou složitější správu klíčů a API. Tessie je jednodušší, ale placený prostředník. TeslaMate se zaměřuje hlavně na lokální historii a analýzu jízd.

## Zdroje

- [Home Assistant: integrace Tesla Fleet](https://www.home-assistant.io/integrations/tesla_fleet/)
- [Tesla: Fleet API](https://developer.tesla.com/docs/fleet-api/)
- [Tesla: autentizace Fleet API](https://developer.tesla.com/docs/fleet-api/authentication/overview)
- [Tesla: účtování a limity](https://developer.tesla.com/docs/fleet-api/billing-and-limits)

