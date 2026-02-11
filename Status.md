
# Joinly status


### Kontinuerlig utveckling och integration (CI) av en social applikation
I denna projektuppgift ska ni i grupp planera, utveckla, integrera och lansera en social webbapplikation med fokus på kontinuerlig utveckling, automation och säker drift i molnmiljö. Projektet genomförs parallellt med kursens undervisningsmoment och utgör kursens examinerande del.

Arbetet ska genomföras med ett DevSecOps-orienterat arbetssätt, där utveckling, testning och säkerhet ses som en sammanhängande helhet snarare än separata faser.

I praktiken ska alla moment representeras i kod som automatiseras som kontinuerlig integration i en produkt.

## Bakgrundsbeskrivning
Moderna webbaserade och sociala applikationer utvecklas i miljöer där kraven på förändringstakt, stabilitet och säkerhet är höga. För att möta dessa krav används idag arbetssätt där:

* ✅ funktionalitet utvecklas och integreras löpande
> Det finns automatiserad CI-pipeline som körs med Github Actions

* ✅ testning och kvalitetssäkring automatiseras
> Svar: testning i backend: newman, frontend: vite
> kvalitetssäkring: PR review av teamet och reviw från Github copilot.
>
> **TODO**:
> - playwrite
> - kanske sonarcloud för kodkvalite?

* ✅ driftsättning sker kontinuerligt och reproducerbart
> Svar: [Railway](https://railway.com/) för deploy

* ✅ säkerhet och integritet hanteras tidigt i processen
> Svar: npm audit både backend & frontend, se [egen sida för säkerhet](https://github.com/andrey-prokhorov/joinly/wiki/S%C3%A4kerhet-i-projektet)

Projektuppgiften är utformad för att ge er praktisk erfarenhet av dessa principer, med särskilt fokus på CI och säker systemutveckling.

## Varför ska ni utföra detta arbete?
Genom projektet ska ni träna er på att:

* ✅ planera och strukturera krav för kontinuerlig utveckling
* ❌ bryta ned funktionalitet genom feature slicing och user flows
* ❌ formulera funktionella krav som beteenden och scenarier (BDD)
* ✅ bygga och använda automatiserade CI-pipelines
* ✅ integrera säkerhet, identitet och integritet i utvecklingsflödet

Projektet syftar till att utveckla både teknisk förståelse och förmåga att arbeta strukturerat och reflekterande i ett modernt utvecklingsteam.

## Vad ska ni leverera?
* Gruppens leverans
* Källkod i ett git-repository
* Automatiserad CI-pipeline
* Dokumentation / script och kodstrukturer som beskriver och reflekterar arkitektur, flöden och tekniska val

> Svar:
> * Källkod i ett git-repository: [Joinly-repo](https://github.com/andrey-prokhorov/joinly) med automatiserad CI-pipeline
> * Dokumentation: README i repot, en sida för [Arkitektur](https://github.com/andrey-prokhorov/joinly/wiki/Arkitektur) och [Säkerhet](https://github.com/andrey-prokhorov/joinly/wiki/S%C3%A4kerhet-i-projektet).

## Individens ansvar
Varje gruppmedlem ska vara aktiv och produktiv i projektet samt kunna redogöra för projektets tekniska och metodiska delar.

# Er projektuppgift

## Vad ska ni göra?
Ni ska som grupp utveckla en social webbapplikation, vars detaljer förhandlas med läraren.

Applikationen ska möjliggöra att användare:

* skapar konto och loggar in
* ingår i mindre, avgränsade grupper (”circles”)
* delar innehåll eller meddelanden inom sin grupp
* har tydliga gränser för åtkomst, behörighet och synlighet

Projektidén fungerar som en ram, inte som ett färdigt kravdokument.

Ni förväntas själva:

* identifiera relevanta funktioner
* prioritera vilka features som utvecklas
* beskriva funktionalitet genom user flows och BDD-scenarier
* dela upp produktionen i feature slices - inte i **teknologier **eller **systemdelar**.
* Hur ska ni lösa uppgiften?
* Ni ska lösa uppgiften genom att arbeta kontinuerligt och iterativt enligt de metoder och tekniker som behandlas i kursen.

Arbetet ska bland annat innefatta:

* ❌ Feature slicing – funktionalitet delas upp i vertikala, värdeskapande delar
* ❌ User flows – beskrivning av hur användare interagerar med systemet
* ❌ BDD / beteendebeskrivningar – scenarier som grund för utveckling och test
* ✅ Versionshantering med git – arbete i feature branches
* ✅ CI/CD-pipelines – automatiserad build, test och deployment
* ✅ Säkerhet och integritet – grundläggande skydd av data, identitet och åtkomst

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
