---
title: "myUplink v Home Assistantu: tepelné čerpadlo, cloud a provoz"
seoTitle: "myUplink a Home Assistant: NIBE, monitoring a ovládání"
integrationName: "myUplink"
description: "Jak připojit myUplink a tepelné čerpadlo k Home Assistantu, nastavit OAuth, sledovat provoz a bezpečně automatizovat."
cas: "15 minut čtení"
obtiznost: "Střední"
kontrola_zdroju: "2026-12-01"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/myuplink-home-assistant.png"
obrazek_alt: "Tepelné čerpadlo propojené přes zabezpečený cloud s Home Assistantem a přehledem teplot"
temata: ["myUplink", "NIBE", "Tepelné čerpadlo", "OAuth", "Energie"]
related: ["navody/topeni-podle-rezimu", "navody/prehled-spotreby-elektriny", "pomoc/vypadek-internetu"]
translationKey: "integrations.myuplink-home-assistant"
---

Integrace **myUplink** načítá data a ovládací prvky zařízení připojených ke cloudové službě myUplink. Typickým příkladem je tepelné čerpadlo NIBE, ale podporované jsou i další značky a systémy používající tuto platformu. Dostupné entity určuje konkrétní zařízení a data, která výrobce zveřejní přes API.

Jde o **cloud polling**. Home Assistant potřebuje internet, účet myUplink a OAuth aplikaci. Některé změny přes entity `switch`, `select` a `number` mohou vyžadovat placené předplatné myUplink. Integrace nemění bezpečnostní limity ani servisní nastavení tepelného čerpadla.

## Registrace aplikace a připojení

1. Založte účet na [myUplink](https://myuplink.com/register) a ověřte, že v něm zařízení vidíte.
2. Na [myUplink Applications](https://dev.myuplink.com/apps) vytvořte aplikaci.
3. Jako callback URL vložte `https://my.home-assistant.io/redirect/oauth`.
4. Uložte Client ID a Client Secret do správce hesel.
5. V Home Assistantu otevřete **Nastavení → Zařízení a služby → Přidat integraci → myUplink**.
6. Vložte aplikační údaje, přihlaste se a povolte přístup.

Bez služby My Home Assistant lze použít `<VAŠE_HA_URL>/auth/external/callback`; při autorizaci musíte otevřít stejnou URL. Přihlašovací údaje nepatří do `configuration.yaml`.

## Co se objeví v Home Assistantu

Každý systém a jeho moduly se zobrazí jako zařízení. Podle modelu mohou vzniknout senzory teplot, energie, provozních hodin a stavu kompresoru, binární senzory alarmu a spojení, měnitelné hodnoty, volby a přepínače. Firmware se může zobrazit jako aktualizace, ale vlastní instalace probíhá přes myUplink.

Počet entit může být od několika po stovky. Nejdřív zapněte pouze ty, které potřebujete, a pojmenujte je podle funkce. Některé energetické logy a surové hodnoty jsou ve výchozím stavu vypnuté. Názvy a ID v příkladech jsou pouze orientační.

## Příklad 1: málo teplé vody

Nahraďte ID senzoru a mobilní notifikační službu. Celý blok vložte do nové automatizace.

```yaml
alias: myUplink – málo teplé vody
triggers:
  - trigger: numeric_state
    entity_id: sensor.nibe_teplota_zasobniku
    below: 42
    for: "00:10:00"
conditions: []
actions:
  - action: notify.mobile_app_telefon
    data:
      title: "Teplá voda"
      message: "Teplota v zásobníku klesla pod 42 °C."
mode: single
```

Hranici zvolte podle instalace a doporučení technika. Automatizace pouze upozorňuje a nemění řízení čerpadla.

## Příklad 2: alarm zařízení

```yaml
alias: myUplink – aktivní alarm čerpadla
triggers:
  - trigger: state
    entity_id: binary_sensor.nibe_alarm
    from: "off"
    to: "on"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Alarm tepelného čerpadla"
      message: "myUplink hlásí aktivní alarm. Zkontrolujte aplikaci a zařízení."
mode: single
```

U závažné chyby postupujte podle dokumentace výrobce nebo volejte servis; Home Assistant není náhradou ochranných funkcí zařízení.

## Ovládání s rozvahou

Pokud integrace vytvoří měnitelnou `number` nebo `select` entitu, lze upravit například posun topné křivky či režim. Nejdřív změnu vyzkoušejte ručně a sledujte její skutečný význam. Nepřepisujte rychle hodnoty v krátkých intervalech a nevytvářejte smyčku mezi automatizací Home Assistantu a plánem v myUplink.

## Když data chybí

- Ověřte internet, stav myUplink a připojení zařízení ke cloudu.
- Zkontrolujte OAuth oprávnění a případně znovu načtěte integraci.
- Chybějící ovládací entity mohou souviset s modelem, oprávněním nebo předplatným.
- Hodnoty se aktualizují podle limitů API, nikoli v reálném čase.
- Při stovkách entit vypněte nepotřebné; nesnažte se odhadovat význam nejasného datového bodu.
- Po změně firmwaru zkontrolujte názvy a dostupnost entit před spuštěním automatizací.

myUplink je vhodný pro přehled, upozornění a opatrné úpravy podporovaných parametrů. Protože data procházejí cloudem, dostupnost závisí na internetu a službě poskytovatele.

## Zdroje

- [Home Assistant: integrace myUplink](https://www.home-assistant.io/integrations/myuplink/)
- [myUplink: vývojářský portál](https://dev.myuplink.com/)
- [myUplink: podporované systémy](https://myuplink.com/works-with-myuplink)
- [Home Assistant: aplikační údaje OAuth](https://www.home-assistant.io/integrations/application_credentials/)
