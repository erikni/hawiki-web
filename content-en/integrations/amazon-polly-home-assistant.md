---
title: "Amazon Polly in Home Assistant: cloud text to speech"
seoTitle: "Amazon Polly and Home Assistant: configuring cloud TTS"
integrationName: "Amazon Polly"
description: "Configure Amazon Polly TTS in configuration.yaml, choose a voice and play Home Assistant announcements securely."
cas: "12 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-10"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/amazon-polly-home-assistant.png"
obrazek_alt: "A Home Assistant message converted into audio by the Amazon Polly cloud service"
temata: ["Amazon Polly", "TTS", "AWS", "Voice announcements", "Cloud"]
related: ["integrations/google-cloud-home-assistant", "integrations/google-translate-tts-home-assistant", "integrations/piper-home-assistant"]
translationKey: "integrations.amazon-polly-home-assistant"
---

The **Amazon Polly** integration turns Home Assistant text into speech through AWS. It offers multiple languages, voices and formats, but it is a paid cloud service rather than local TTS. AWS charges for processed characters by voice type; verify current free-tier eligibility and prices in your AWS account.

## Credentials and configuration

Create a separate AWS identity with the minimum Polly permission and never use the root account. Treat the access key as a password and configure billing alerts. This integration is configured in `configuration.yaml`, not the normal UI flow.

Insert this complete starting block, replace both values and restart Home Assistant:

```yaml
tts:
  - platform: amazon_polly
    aws_access_key_id: REPLACE_AWS_ACCESS_KEY_ID
    aws_secret_access_key: REPLACE_AWS_SECRET_ACCESS_KEY
    region_name: eu-central-1
```

Prefer storing keys in `secrets.yaml` and referencing them with `!secret`. An AWS profile is another option; do not provide both a profile and explicit keys.

Options include voice, MP3, Ogg Vorbis or PCM output, sample rate, plain text or SSML, and a supported engine. Voice and engine availability depend on the region. Begin with defaults and change one option at a time.

## Uses, privacy and faults

- Announce an open window before leaving.
- Report a finished washing cycle only during daytime and in an occupied room.

Message text is sent to AWS, so exclude passwords, alarm codes and unnecessary personal data. Generated audio can be cached and replayed, reducing requests, but sensitive announcements should not remain in a persistent cache.

If synthesis fails, check region, IAM permission, voice name, engine availability and the Home Assistant log. Separate synthesis errors from playback errors by confirming that the target `media_player` can retrieve and decode the audio. Revoke and replace any key accidentally committed to a repository.

## Sources

- [Home Assistant: Amazon Polly integration](https://www.home-assistant.io/integrations/amazon_polly/)
- [AWS: What is Amazon Polly?](https://docs.aws.amazon.com/polly/latest/dg/what-is.html)
