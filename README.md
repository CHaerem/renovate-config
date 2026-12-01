# renovate-config

Felles [Renovate](https://docs.renovatebot.com/)-regelsett for repoene mine.
Hvert repo arver det med en `renovate.json` som denne:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>CHaerem/renovate-config"]
}
```

Reglene står i [`default.json`](default.json):

- Sikkerhetsfikser, patch, minor og digest merges av Renovate selv, men bare
  når repoets CI er grønn. Et repo uten sjekker får PR-er, men ingenting
  merges av seg selv.
- Ikke-major-oppdateringer samles i én PR per repo.
- Låsefilene friskes opp mandag morgen.
- En ny versjon må være tre dager gammel før PR-en kommer.
- Major-versjoner venter på meg.

Repoet er offentlig fordi Renovate ikke lar et offentlig repo lese regler fra
et privat repo. Det inneholder bare regler, ingen hemmeligheter.
