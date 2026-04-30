# Kurs 3: Övrigt och framtida förbättringar

Den här sidan dokumenterar säkerhets- och infrastrukturfeatures som vi medvetet
valt att inte implementera inom ramen för kursprojektet, men som hade varit
standard i ett skarpt live-projekt. Att känna till vad som saknas, och varför,
är en del av ett moget DevSecOps-arbetssätt.

---

## GitHub Security-features vi inte aktiverat

### Dependabot

GitHub Dependabot kan automatiskt skapa pull requests när ett npm-paket har en
tillgänglig uppdatering, och skicka säkerhetsvarningar direkt i repot när en
dependency får en känd CVE.

Vi kör `npm audit` i CI-pipelinen (`api-ci.yml` och `app-ci.yml`) som blockerar
merge vid HIGH/CRITICAL-sårbarheter. Det innebär att vi *upptäcker* problemet,
men att åtgärda det kräver att en person manuellt kör `npm audit fix` och skapar
en PR. Dependabot hade automatiserat det steget och minskat den tid en sårbarhet
kan ligga oadresserad mellan att den upptäcks och att en fix mergas.

**Varför vi inte aktiverat det:** Dependabot-PR:ar kräver granskningskapacitet
från teamet. I ett kortare kursprojekt valde vi att prioritera manuell kontroll
via `npm audit` i CI framför att hantera en ström av automatiska
uppdaterings-PR:ar parallellt med allt annat.

---

### Code scanning (CodeQL)

GitHub erbjuder inbyggd statisk kodanalys via CodeQL, gratis för publika repor.
Det analyserar TypeScript-koden automatiskt vid varje push och letar efter:

- Potentiella injektionssårbarheter (SQL, command injection)
- Osäkra mönster för autentisering och auktorisering
- Dataflödesanalys, t.ex. om otestad användarinput kan nå ett databasanrop

Vi har i stället en Newman-testsvit som aktivt testar SQL injection mot live-API:t,
och vi genomförde en manuell STRIDE-hotmodellering (se [[Kurs3-STRIDE]]). CodeQL
hade kompletterat det med kontinuerlig statisk analys av koden utan att kräva att
vi skriver specifika testfall för varje angreppsvektor.

**Varför vi inte aktiverat det:** CodeQL-analysen tar 5-15 minuter per körning
och genererar ofta falska positiver som tar tid att granska och avfärda. Vi
bedömde att befintlig Newman-testsvit och manuell säkerhetsanalys gav tillräcklig
täckning för kursprojektets storlek.

---

### Secret scanning

GitHub Secret scanning varnar automatiskt om tokens, API-nycklar eller lösenord
av känt format råkar committas till repot, inklusive i historiken.

Vi hanterar detta manuellt: grep-baserad sökning i pre-commit-flödet, `.env` i
`.gitignore`, och granskning av varje PR. I praktiken committas aldrig `.env`
eftersom `.gitignore` blockerar det, men det skyddar inte mot att någon råkar
klistra in ett hårdkodat lösenord direkt i källkod. Secret scanning hade fångat
det automatiskt.

**Varför vi inte aktiverat det:** Ingen teknisk anledning. Det är en
en-klicks-aktivering under Settings > Security. I ett live-projekt hade det
aktiverats från dag ett utan tvekan.

---

### Environment protection rules

**Viktigt att skilja från branch protection**, som vi *har* aktiverat.

Branch protection (Settings > Branches) är en gate på *koden*: det kräver att
en PR är godkänd av en reviewer och att CI är grön innan kod kan mergas till
`main`. Det skyddar mot att dålig kod tar sig in i kodbasen.

Environment protection rules (Settings > Environments) är en separat gate
specifikt på *deploy-steget* i en workflow. Man skapar en namngiven miljö,
t.ex. "production", och kopplar den till deploy-jobbet i `deploy-api.yml`.
Sedan kan man kräva att en eller flera personer klickar "Approve" i GitHub UI
innan det jobbet får köra, även om koden redan är mergad och CI är grön.

I vår nuvarande pipeline händer detta automatiskt: kod mergas till `main`,
CI är grön, Docker-image byggs och Railway deployas. Ingen människa approvar
det sista steget. I ett live-projekt med riktiga användare hade vi lagt till
detta godkännandesteg som ett sista skyddslager före produktion.

**Varför vi inte implementerat det:** Gruppen är liten och arbetar koordinerat.
Branch protection med PR-review är den primära gate:en, och vi bedömde att ett
extra deploy-godkännande inte tillförde tillräckligt värde i ett kursprojekt
där hela teamet ändå följer varje merge.

---

## E2E-tester mot live-miljö

Playwright E2E-tester körs mot live Railway-API:t (se `app-playwright.yml`).
Det skapar en strukturell konflikt med vår rate limiting: login-endpointen
tillåter max 5 försök per e-postadress per 15 minuter, och kvoten lagras
in-memory i Express-processen på Railway.

Upprepade CI-körningar under felsökning konsumerade kvoten, och efterföljande
körningar med korrekta credentials blockerades av rate limitern i stället för
att misslyckas på fel lösenord. Problemet är att testerna och säkerhetsfunktionen
motarbetar varandra i samma miljö.

**Nuvarande lösning:** `|| true` på test-steget i workflowen. Testerna kör
alltid och rapporten laddas upp som artifact, men steget blockerar aldrig merge.
Det är ett medvetet kompromissval som dokumenteras här.

**Rätt lösning i ett live-projekt:** Koppla loss E2E-testerna från Railway
helt och hållet. API:et startas som en bakgrundsprocess direkt i CI-jobbet med
`RATE_LIMIT_ENABLED=false`, och Playwright körs mot den lokala instansen:

```yaml
- name: Build and start API
  working-directory: api
  run: |
    npm run build
    RATE_LIMIT_ENABLED=false node dist/index.js &

- name: Wait for API to be ready
  run: npx wait-on http://localhost:3001/api/health --timeout 30000

- name: Run Playwright tests
  working-directory: app
  env:
    VITE_API_BASE_URL: http://localhost:3001
  run: npx playwright test
```

Playwright's inbyggda `webServer`-konfiguration i `playwright.config.ts` hanterar
redan frontend-servern (Vite). Resultatet: deterministiska tester, oberoende av
Railway, inga rate limiting-konflikter, och testerna fungerar på varje PR.

---

## Röda "Deployments" i GitHub-sidopanelen

GitHub visar röda deployment-markeringar i repots högra sidopanel. Det beror på
en Railway-GitHub-integration som kopplades ihop tidigt i projektet (Kurs 2).
Den integrationen försöker deploya direkt från varje GitHub-push utan att bygga
en Docker-image, vilket inte fungerar med vår nuvarande arkitektur och därför
failar.

Den aktiva deployment-pipelinen, GitHub Actions > Docker > GHCR >
Railway CLI redeploy, dokumenteras i [[Kurs3-Deploy]]. Den gamla integrationen
är inaktiv i praktiken men syns fortfarande i GitHub UI och kan inte enkelt
tas bort utan att koppla bort den från Railway-sidan.
