# Prosjektoppfølgingsverktøy

En Excel-arbeidsbok for månedlig prosjektoppfølging av budsjett, påløpte kostnader og sluttprognose.

## Innhold

- `Prosjektoppfolging.xlsx` – arbeidsbok med dashboard, aktiviteter, månedlig kostnadsplan, faktiske kostnader, forutsetninger og endringslogg.

## Kom i gang

1. Åpne arbeidsboken i Excel og erstatt de merkede eksempeldataene.
2. Fyll inn prosjektperiode, rapporteringsdato og standardsatser på arket **Forutsetninger**.
3. Registrer aktiviteter og budsjetter på **Aktiviteter**. Bruk en unik aktivitets-ID per rad.
4. Velg budsjettperiodisering på **Dashboard**: aktivitetsbasert, lineær eller S-kurve. Aktivitetsfordelingen for den opprinnelige grunnplanen registreres per aktivitet og måned på **Forutsetninger**; den endres ikke når periodiseringsvalget eller prognosen oppdateres.
5. Fordel løpende forventede beløp og/eller timer per måned på **Kostnadsplan**.
6. Registrer faktiske kostnader på **Faktiske kostnader**. Bruk manuelt beløp for innkjøp eller timer for timekostnader.
7. Se status og diagrammer på **Dashboard**. Større prognoseendringer kan føres i **Endringslogg**.

## Timesatser

Standardsatser per kostnadstype vedlikeholdes på **Forutsetninger**. En individuell sats kan overstyre standardsatsen ved å registrere aktivitets-ID og sats i tabellen for individuelle satser. Aktivitetsrater og faktisk timekost beregnes videre fra disse satsene.

## Diagrammer og planhorisont

Dashboardets budsjettkurve følger valgt periodisering: aktivitetsbasert grunnplan fra **Forutsetninger**, jevn lineær fordeling eller en standardisert S-kurve. Valget påvirker bare kurven, ikke aktivitetenes budsjetter eller kostnadsplanen. Prognosekurven viser faktiske kostnader til og med rapporteringsdato pluss planlagte kostnader etter rapporteringsmåneden fra **Kostnadsplan**. Ved prosjektslutt skal den derfor stemme med EAC. Diagrammene viser kun registrerte aktiviteter og måneder til prosjektslutt. Kostnadsplanen støtter opptil 24 måneder fra prosjektstart.

## Eksempeldata

Arbeidsboken inneholder demonstrasjonsdata, inkludert en eksempelprofil for opprinnelig budsjettfordeling. Erstatt denne med vedtatt budsjettprofil og egne prosjektverdier før bruk. Ikke legg inn fortrolige person- eller prosjektopplysninger i en offentlig kopi.
