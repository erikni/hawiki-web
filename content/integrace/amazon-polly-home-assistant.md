---
title: "Amazon Polly v Home Assistantu: cloudový převod textu na řeč"
seoTitle: "Amazon Polly a Home Assistant: nastavení TTS v češtině"
integrationName: "Amazon Polly"
description: "Nastavte cloudové TTS Amazon Polly v configuration.yaml, vyberte hlas a bezpečně přehrávejte hlášení z Home Assistantu."
cas: "12 minut čtení"
obtiznost: "Vyšší"
kontrola_zdroju: "2026-12-10"
stav: "Podle dokumentace"
sourceType: "official-docs"
obrazek: "/assets/images/amazon-polly-home-assistant.png"
obrazek_alt: "Textové hlášení z Home Assistantu převáděné cloudovou službou Amazon Polly na zvuk"
temata: ["Amazon Polly", "TTS", "AWS", "Hlasová hlášení", "Cloud"]
related: ["integrace/google-cloud-home-assistant", "integrace/google-translate-tts-home-assistant", "integrace/piper-home-assistant"]
translationKey: "integrations.amazon-polly-home-assistant"
---

Integrace **Amazon Polly** převádí text z Home Assistantu na mluvené hlášení pomocí cloudové služby AWS. Nabízí různé jazyky, hlasy a formáty, ale nejde o bezplatnou lokální službu. AWS účtuje zpracované znaky podle zvoleného typu hlasu; případnou bezplatnou úroveň a aktuální cenu vždy ověřte v účtu AWS.

## Přístup a konfigurace

V AWS vytvořte samostatnou identitu s co nejmenším oprávněním pro Polly. Nepoužívejte kořenový účet. Přístupový klíč považujte za heslo a nastavte upozornění na náklady. Integrace se konfiguruje v souboru `configuration.yaml`, ne běžným průvodcem.

Tento úplný základ vložte do `configuration.yaml`, nahraďte obě hodnoty a Home Assistant restartujte:

```yaml
tts:
  - platform: amazon_polly
    aws_access_key_id: NAHRADTE_AWS_ACCESS_KEY_ID
    aws_secret_access_key: NAHRADTE_AWS_SECRET_ACCESS_KEY
    region_name: eu-central-1
```

Klíče je bezpečnější uložit přes `secrets.yaml` a zde použít `!secret`. Alternativou je profil AWS. Nelze současně zadat profil i dvojici přístupových klíčů.

Volby zahrnují hlas, formát MP3, Ogg Vorbis či PCM, vzorkovací frekvenci, typ textu nebo SSML a podporovaný engine. Hlas i engine musí být dostupné ve zvoleném regionu. Začněte standardním nastavením a jednu volbu měňte vždy samostatně.

## Použití a soukromí

- Krátké oznámení může upozornit na otevřené okno před odchodem.
- Hlášení pračky přehrajte jen v denních hodinách a pouze v obsazené místnosti.

Text se odesílá do AWS, proto do hlášení nevkládejte hesla, kódy alarmu ani zbytečné osobní údaje. Vygenerovaný zvuk lze ukládat do mezipaměti a znovu přehrávat, což omezuje počet požadavků, ale citlivá hlášení do trvalé cache nepatří.

Pokud se zvuk nevytvoří, zkontrolujte region, oprávnění IAM, název hlasu, dostupnost enginu a protokol Home Assistantu. Chybu přehrávání odlište od chyby syntézy: ověřte, zda cílový `media_player` umí formát načíst z adresy Home Assistantu. Klíč, který unikl do repozitáře, okamžitě zneplatněte a nahraďte.

## Zdroje

- [Home Assistant: integrace Amazon Polly](https://www.home-assistant.io/integrations/amazon_polly/)
- [AWS: Co je Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/what-is.html)
