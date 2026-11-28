# spre-subsumsjon

Sender subsumsjonene fra Spleis videre til etterlevelsesstrømmen, slik at det går an å se hvilke lovregler som er brukt i hver sak.

## Hva appen gjør

En subsumsjon beskriver hvordan en lovregel er brukt på en sak. Appen leser subsumsjonene fra Spleis og sender dem videre i et fast format. Den sender også med når et vedtak er fattet eller en vedtaksperiode er forkastet, slik at mottakerne vet hvilke subsumsjoner som til slutt ble del av et vedtak.

## Integrasjoner

- **Mottar** subsumsjoner fra Spleis på topicen `tbd.subsumsjon.v1`, og vedtak og forkastinger fra rapiden.
- **Sender** til topicen `flex.omrade-helse-etterlevelse`. Blant annet [sparkiv-subsumsjon](https://github.com/navikt/sparkiv-subsumsjon) og [spydig](https://github.com/navikt/spydig) leser den.
