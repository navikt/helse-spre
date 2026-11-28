# spre-gosys

Journalfører et notat med en oppsummering når Spleis har fattet et vedtak, annullert et vedtak eller utbetalt feriepenger. Notatene havner i Joark, og saksbehandlere ser dem i Gosys.

## Hva appen gjør

- **Vedtak:** Når et vedtak er fattet, lager appen en PDF med en oppsummering av vedtaket og utbetalingen og journalfører den. For selvstendig næringsdrivende tar den med opplysninger om forsikringen.
- **Annullering:** Når Spleis annullerer en eller flere vedtaksperioder, journalfører appen et notat om annulleringen.
- **Feriepenger:** Når feriepenger er utbetalt, journalfører appen et notat om utbetalingen.

Appen sjekker for duplikater, så samme hendelse gir bare én journalpost.

## Integrasjoner

- **Mottar** hendelser fra Spleis på rapiden.
- **Henter** navn på personen fra Speed, navn på arbeidsgiveren fra Enhetsregisteret og forsikringsopplysninger fra sp-forsikring.
- **Lager** PDF-en med [sprinter](https://github.com/navikt/helse-sprinter).
- **Journalfører** i Joark (`dokarkiv`).
