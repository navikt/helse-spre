# spre-sykmeldt

Sender opplysninger fra Spleis til den sykmeldte, slik at hen får se og uttale seg om dem.

Denne appen må ikke forveksles med [sporbar](https://github.com/navikt/helse-sporbar).

## Hva appen gjør

Når Spleis legger inntekter fra a-ordningen til grunn fordi arbeidsgiveren ikke har sendt inntektsmelding, sender appen inntektene videre. Den sykmeldte får dem forelagt på nav.no.

## Integrasjoner

- **Mottar** `skatteinntekter_lagt_til_grunn` fra Spleis på rapiden.
- **Sender** opplysningene på topicen `tbd.forelagte-opplysninger`, som `flex-inntektsmelding-status` (Team Flex) leser. Topicen er definert i [`.nais/topic-forelagte-opplysninger.yaml`](../.nais/topic-forelagte-opplysninger.yaml).
