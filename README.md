# diagnosekoder

Dette prosjektet publiserer en npm pakke _@navikt/diagnosekoder_ (tilgjengelig på [Github Package Registry](https://github.com/navikt/diagnosekoder/pkgs/npm/diagnosekoder) eller [npmjs](https://www.npmjs.com/package/@navikt/diagnosekoder))
og en java (kotlin) pakke [_(no.nav.helse.diagnosekoder)_](https://github.com/navikt/diagnosekoder/packages/1919232), som 
inneholder diagnosekoder av type **ICD-10** og **ICPC-2**.

Disse er tenkt brukt i diverse systemer utviklet i Nav.

Mer informasjon om disse data finnes her: https://www.ehelse.no/kodeverk-og-terminologi

Informasjonen (diagnosekodene) blir hentet fra api tilgjengeligjort her: https://fat.kote.helsedirektoratet.no/index.html

Versjonsnr vil følge semver, det vil si at vanlige årlige oppdateringer som er bakoverkompatible blir oppdatert med minor versjonsnr.
Minor versjonsnr settes til årstallet for diagnosekodene (for eksempel `1.2026.0`).

### Hvilke koder er med

- **ICD-10**: bare koder som rapporteres til NPR (`Rapporteres_til_NPR` er `Ja`).
- **ICPC-2**: bare koder under _Diagnoser/sykdommer_ og _Symptomer og plager_.
- Koder som utløp før datoen i [configs/valid-after.txt](configs/valid-after.txt) er fjernet.
- Punktum er fjernet fra koden (`A00.0` blir `A000`), og teksten er kortversjonen (maks 60 tegn).

## Bruk diagnosekodene i ditt prosjekt

### typescript/javascript

Du må allerede ha satt opp prosjektet ditt til å hente @navikt-scopet fra github packages.

```
yarn add @navikt/diagnosekoder
```

eller

```
pnpm add @navikt/diagnosekoder
```

Etter installasjon kan diagnosekoder importeres og brukes slik:

```typescript
import { ICD10, DiagnosekodeSearcher } from '@navikt/diagnosekoder';

// Søk i kode og tekst uavhengig av store/små bokstaver, med paginering (sidestørrelse 20, side 1)
const searcher = new DiagnosekodeSearcher(ICD10, 20);
const { diagnosekoder, hasMore } = searcher.search('kolera', 1);
```

### Java

Se instruksjoner for installasjon på [pakke-siden](https://github.com/navikt/diagnosekoder/packages/1919232).

Eksempel på bruk fra java:

```java
import no.nav.helse.diagnosekoder.Diagnosekoder;
import java.util.Map;

public class Main {
   public static void main(String[] args) {
      Map<String, Diagnosekoder.ICD10> dk = Diagnosekoder.icd10;
      int count = dk.size();
      System.out.println("Diagnosekode count: " + count);
   }
}
```

## Oppdatering av publiserte diagnosekoder

Det kommer normalt ny versjon av diagnosekodene hvert år. Publisering av nye diagnosekoder på Helsedirektoratets 
webtjeneste skjer 1. januar. Derfor bør kodegenerator kjøres og ny pakkeversjon med oppdatert minor versjon (år) 
publiseres snarest mulig etter dette.

### Publiseringsprosedyre

#### Via Github Actions

1. Opprett en ny branch på repoet.
2. Kjør github action workflow [Generate diagnose codes](https://github.com/navikt/diagnosekoder/actions/workflows/generate-codes.yml) på ny branch.
   - Fyll inn valid-after dato på formatet `YYYY-mm-dd` for å filtrere bort diagnosekoder som utløp før denne datoen.
     Datoen lagres i _configs/valid-after.txt_. Står feltet tomt, brukes datoen som allerede ligger der.
3. Kjør github action workflow [Increment package versions](https://github.com/navikt/diagnosekoder/actions/workflows/increment-version.yml) på branch du jobber på.
   - Velg inkrementeringsmåte _(patch eller year)_.
   - For årlig oppdatering av nye diagnosekoder, velg _year_ og fyll inn korrekt årstall i inputfeltet for det.
   - For bugfikser eller andre bakoverkompatible endringer som ikke er en ny "årlig oppdatering", velg _patch_.
4. Lag PR med endringene actions har generert fra branch til main
5. Review og merge PR til main
6. Kjør github action workflow [Publish java and npm packages](https://github.com/navikt/diagnosekoder/actions/workflows/publish.yml) på main.
   Dette publiserer ny versjon av npm-pakken til GitHub Packages og npmjs, og java-pakken til GitHub Packages.

#### Lokalt
Hvis man ikke vil gjøre det via github actions kan nye koder og versjonsoppdatering også gjøres lokalt:
1. Sjekk ut koden
2. Oppdater valid-after-datoen i _configs/valid-after.txt_ ved behov
3. Kjør kodegenerator og test resultatet (krever Node.js 23 eller nyere og Java 21)
   ```shell
   pnpm install && 
   pnpm --filter @navikt/diagnosekoder run build &&
   pnpm --filter diagnosekode-generator run generate &&
   pnpm --filter @navikt/diagnosekoder run test &&
   cd java/diagnosekoder &&
   ./gradlew test &&
   cd ../..
   ```
4. Oppdater versjon på @navikt/diagnosekoder npm pakke med `npm version <versjon> --no-git-tag-version` i _packages/@navikt/diagnosekoder_ viss ny versjon skal publiseres.
5. Oppdater versjon på no.nav.helse.diagnosekoder kotlin pakke i _java/diagnosekoder/version.txt_ viss ny versjon skal publiseres.
6. Commit og push endringer.

## Henvendelser

Dette prosjektet er vedlikeholdt av [navikt/k9saksbehandling](CODEOWNERS) 

Spørsmål knyttet til koden eller prosjektet kan stilles som
[issues](https://github.com/navikt/diagnosekoder/issues) her på GitHub

### For Nav-ansatte

Interne henvendelser kan sendes via Slack i kanalen [#team-sykmelding](https://nav-it.slack.com/archives/CMA3XV997) eller [#team-sykdom-i-familien](https://nav-it.slack.com/archives/CNGKVQVJ9)
