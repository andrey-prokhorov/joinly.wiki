# Joinly

> Senast uppdaterad: 2026-04-29

**Joinly** är en inlämningsuppgift inom kursen "[DevSecOps med säkerhetsinriktning](https://www.nbi-handelsakademin.se/utbildningar/it-tech/devsecops-med-sakerhetsinriktning/)" på NBI-Handelsakademin. Beskrivning av uppgift finns på [denna sida](https://dsoht25d-hak.lms.nodehill.se/article/projektuppgift-devsevops-kultur-processer-och-automation).

## Kurs 3:
* App (frontend): https://app-production-joinly.up.railway.app/
* Api (backend): https://api-production-4072.up.railway.app/api/health

> **Registrering är stängd** i live-miljön. `REGISTRATION_ENABLED=false` är satt i Railway som skydd mot obehöriga och trafik/kostnader. Testinloggning bifogas vid inlämningen.

* Uptime Kuma för Joinly: https://uptime.coderebel.se/status/joinly

- Docker GHCR -> Railway

All dokumentation för Kurs 3 finns under sidor som börjar med **Kurs3**. Börja här: [Kurs3-Arkitektur](Kurs3-Arkitektur)

| Sida | Innehåll |
|------|----------|
| [Kurs3-Arkitektur](Kurs3-Arkitektur) | Översikt, STRIDE-koppling, containerisering |
| [Kurs3-STRIDE](Kurs3-STRIDE) | Hotmodellering och säkerhetsanalys |
| [Kurs3-Loggning](Kurs3-Loggning) | Pino strukturerad loggning |
| [Kurs3-Rate-Limiting](Kurs3-Rate-Limiting) | Rate limiting på write-endpoints |
| [Kurs3-Deploy](Kurs3-Deploy) | Deployment på Railway |
| [Kurs3-Deploy-Logg](Kurs3-Deploy-Logg) | Detaljerad deploy-logg |
| [Kurs3-Incidenthantering](Kurs3-Incidenthantering) | Incidenthantering och post-mortem |
| [Kurs3-Ovrigt](Kurs3-Ovrigt) | Ej implementerade features och framtida förbättringar |

---

## Vad vi byggde (Kurs2)

Joinly är en social webbapplikation för att hitta sällskap till aktiviteter som löpning, cykling och motorcykelturer. Användare kan skapa och anmäla sig till events, och chatta med andra deltagare inom ett event.

### Hur vi mappade uppgiftskraven

| Uppgiftskrav | Vår implementation |
|---|---|
| Skapa konto och logga in | JWT-baserad autentisering med register, login och logout |
| Avgränsade grupper ("circles") | Events med registrering - varje event är en avgränsad grupp |
| Dela meddelanden inom grupp | Chat inom events - bara registrerade deltagare kan skriva och läsa |
| Åtkomst, behörighet, synlighet | ACL-middleware med 24 databasdrivna regler och ägarskapskontroll |
| CI/CD-pipeline | GitHub Actions med 3 jobb: audit, lint+build, integrationstester |
| Testning | Newman API-tester (104 req, 208 assertions) + Vitest unit-tester |
| Säkerhet | JWT, bcrypt, rate limiting, Helmet, prepared statements, UUID-validering |

### Teknikstack

| Del | Teknologi |
|-----|-----------|
| Backend | Node.js 22 / Express 5 / TypeScript |
| Databas | SQLite (better-sqlite3) |
| Autentisering | JWT (jsonwebtoken + bcrypt) |
| Frontend | Vite + React 19 + TypeScript |
| UI-bibliotek | Material UI (MUI) |
| Routing | TanStack Router (filbaserad) |
| Linting | Biome (backend + frontend) |
| Tester | Newman (API-integration + SQL injection), Vitest (unit) |
| CI/CD | GitHub Actions |

### Funktionalitet

- **Registrering och inloggning** - Skapa konto, logga in/ut med JWT-tokens
- **Events** - Skapa, visa, redigera och ta bort aktiviteter med kategori, stad och datum
- **Eventanmälan** - Anmäl/avanmäl dig, skaparen auto-registreras
- **Chat** - Registrerade deltagare kan chatta inom ett event
- **Rollbaserad åtkomstkontroll** - ACL-middleware styr vad varje roll får göra
- **Mina events** - Se events du är anmäld till och events du skapat
- **Filtrering (backend)** - API-endpoint för att filtrera events på stad, kategori och datum (ej kopplad till frontend ännu)
- **Fysisk säkerhet** - Alla endpoints kräver inloggning (utom register/login/health)

---

# Beskrivning av uppgift


### Kontinuerlig utveckling och integration (CI) av en social applikation
I denna projektuppgift ska ni i grupp planera, utveckla, integrera och lansera en social webbapplikation med fokus på kontinuerlig utveckling, automation och säker drift i molnmiljö. Projektet genomförs parallellt med kursens undervisningsmoment och utgör kursens examinerande del.

Arbetet ska genomföras med ett DevSecOps-orienterat arbetssätt, där utveckling, testning och säkerhet ses som en sammanhängande helhet snarare än separata faser.

I praktiken ska alla moment representeras i kod som automatiseras som kontinuerlig integration i en produkt.

## Bakgrundsbeskrivning
Moderna webbaserade och sociala applikationer utvecklas i miljöer där kraven på förändringstakt, stabilitet och säkerhet är höga. För att möta dessa krav används idag arbetssätt där:

* funktionalitet utvecklas och integreras löpande
* testning och kvalitetssäkring automatiseras
* driftsättning sker kontinuerligt och reproducerbart
* säkerhet och integritet hanteras tidigt i processen
* Projektuppgiften är utformad för att ge er praktisk erfarenhet av dessa principer, med särskilt fokus på CI och säker systemutveckling.

## Varför ska ni utföra detta arbete?
Genom projektet ska ni träna er på att:

* planera och strukturera krav för kontinuerlig utveckling
* bryta ned funktionalitet genom feature slicing och user flows
* formulera funktionella krav som beteenden och scenarier (BDD)
* bygga och använda automatiserade CI-pipelines
* integrera säkerhet, identitet och integritet i utvecklingsflödet

Projektet syftar till att utveckla både teknisk förståelse och förmåga att arbeta strukturerat och reflekterande i ett modernt utvecklingsteam.

## Vad ska ni leverera?
* Gruppens leverans
* Källkod i ett git-repository
* Automatiserad CI-pipeline
* Dokumentation / script och kodstrukturer som beskriver och reflekterar arkitektur, flöden och tekniska val

## Individens ansvar
Varje gruppmedlem ska vara aktiv och produktiv i projektet samt kunna redogöra för projektets tekniska och metodiska delar.

# Er projektuppgift

## Vad ska ni göra?
Ni ska som grupp utveckla en social webbapplikation, vars detaljer förhandlas med läraren.

Applikationen ska möjliggöra att användare:

* skapar konto och loggar in
* ingår i mindre, avgränsade grupper ("circles")
* delar innehåll eller meddelanden inom sin grupp
* har tydliga gränser för åtkomst, behörighet och synlighet

Projektidén fungerar som en ram, inte som ett färdigt kravdokument.

Ni förväntas själva:

* identifiera relevanta funktioner
* prioritera vilka features som utvecklas
* beskriva funktionalitet genom user flows och BDD-scenarier
* dela upp produktionen i feature slices - inte i teknologier eller systemdelar.
* Hur ska ni lösa uppgiften?
* Ni ska lösa uppgiften genom att arbeta kontinuerligt och iterativt enligt de metoder och tekniker som behandlas i kursen.

Arbetet ska bland annat innefatta:

Feature slicing – funktionalitet delas upp i vertikala, värdeskapande delar
User flows – beskrivning av hur användare interagerar med systemet
BDD / beteendebeskrivningar – scenarier som grund för utveckling och test
Versionshantering med git – arbete i feature branches
CI/CD-pipelines – automatiserad build, test och deployment
Säkerhet och integritet – grundläggande skydd av data, identitet och åtkomst

## Användning av AI-stöd
AI-baserade verktyg (t.ex. kodassistenter eller språkmodeller) får användas som stöd i arbetet, exempelvis för:

* idéarbete och alternativlösningar
* formulering av scenarier eller dokumentation
* refaktorering eller förbättringsförslag
* AI-stöd ersätter inte kravet på förståelse.

Vid handledning och redovisning ska varje gruppmedlem kunna redogöra för:

* sin kod och sina lösningar
* arkitektur- och designval
* hur CI, testning och säkerhet fungerar i projektet

## Struktur för arbetet: arbetsfördelning och tidsplan
Arbetet genomförs i grupp under kursens projekttid.

Ni ansvarar själva för att:

* fördela arbetsuppgifter inom gruppen
* planera vilka features som ska utvecklas och i vilken ordning
* kontinuerligt integrera och verifiera er lösning

Arbetet ska följas upp löpande i dialog med läraren.

# Inlämning och redovisning

## Inlämning
Inlämning sker senast den 5/3 2026, enligt instruktioner i kursen.

Inlämningen ska innehålla länk till repository samt eventuell kompletterande dokumentation.

## Redovisning
Redovisning sker muntligt den 3/3 2026 och ska omfatta:

* applikationens funktionalitet
* arkitektur och teknikval
* CI-lösningar
* säkerhet och integritet
* användning av AI-stöd

# Bedömning och återkoppling

## Bedömning sker mot följande betygskriterier:
Bedömning sker enligt kursplanen och dess betygskriterier (IG–G–VG).

## Återkoppling
Återkoppling ges i samband med redovisning samt via utbildningsportalen.
