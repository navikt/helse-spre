# spre-oppgaver

Forteller Team Flex og Team Helsearbeidsgiver (HAG) hva Spleis gjør med søknader og inntektsmeldinger. De bruker svaret til å avgjøre om dokumentet skal bli en oppgave i Gosys.

## Hva appen gjør

Appen følger hver søknad og inntektsmelding fra den kommer inn til Spleis er ferdig med den, og sender én av disse beskjedene om dokumentet:

- **Ferdigbehandlet:** Spleis har behandlet dokumentet, så det trengs ingen oppgave.
- **Opprett oppgave:** Spleis kan ikke behandle dokumentet, så en saksbehandler må se på det i Gosys.
- **Utsett:** Spleis er ikke ferdig ennå. Beskjeden har et tidspunkt for hvor lenge det skal ventes.

Søknader og inntektsmeldinger som bare gjelder arbeidsgiverperioden, får egne beskjeder.

Se README-ene til [Flex](https://github.com/navikt/sykepengesoknad-arkivering-oppgave) og [HAG](https://github.com/navikt/spinosaurus) for hva som skjer på deres side.

## Integrasjoner

- **Mottar** søknader, inntektsmeldinger og hendelser fra Spleis på rapiden.
- **Sender** beskjedene på topicen `tbd.spre-oppgaver`, som `sykepengesoknad-arkivering-oppgave` (Flex) og `spinosaurus` (HAG) leser. Topicen er definert i [`.nais/topic-spre-oppgaver.yaml`](../.nais/topic-spre-oppgaver.yaml).
