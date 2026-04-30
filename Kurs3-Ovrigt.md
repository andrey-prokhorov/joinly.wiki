# Kurs 3 — Övrigt och framtida förbättringar

Den här sidan dokumenterar säkerhets- och infrastrukturfeatures som vi medvetet
valt att inte implementera inom ramen för kursprojektet, men som hade varit
standard i ett skarpt live-projekt.

---

## GitHub Security-features vi inte aktiverat

### Dependabot

GitHub Dependabot kan automatiskt:

- Skapa pull requests när npm-paket har tillgängliga uppdateringar
- Skicka varningar direkt i repot när en dependency får en känd CVE

Vi kör `npm audit` i CI-pipelinen (se `api-ci.yml` och `app-ci.yml`) som
blockerar merge vid HIGH/CRITICAL-sårbarheter. Det fångar problemet, men
kräver att en människa agerar manuellt. Dependabot hade automatiserat
uppdateringsflödet och minskat den tid en sårbarhet kan ligga oadresserad.

**Varför vi inte aktiverat det:** Dependabot-PR:ar kräver granskningskapacitet
från teamet. I ett kortare kursprojekt med fokus på arkitektur och deployment
valde vi att prioritera manuell kontroll via `npm audit` i CI.

### Code scanning (CodeQL)

GitHub erbjuder inbyggd statisk kodanalys via CodeQL — gratis för publika repor.
Det skulle analysera TypeScript-koden efter:

- Potentiella injektionssårbarheter (SQL, command injection)
- Osäkra mönster för autentisering och auktorisering
- Dataflödesanalys (t.ex. otestad användarinput som når en databasanrop)

**Varför vi inte aktiverat det:** CodeQL-analysen tar 5–15 minuter per körning
och genererar ofta falska positiver som kräver tid att granska. Med befintlig
Newman-testsvit för SQL injection och manuell säkerhetsanalys (se
[STRIDE-hotmodellering](Kurs3-STRIDE)) bedömde vi att nyttan inte motiverade
kostnaden i ett kursprojekt.

### Secret scanning

GitHub Secret scanning varnar automatiskt om tokens, API-nycklar eller
lösenord av känt format committas till repot — även i historiken.

Vi har manuella rutiner för detta: `grep`-baserad sökning i pre-commit-flödet,
`.env` i `.gitignore`, och granskning vid varje PR. Secret scanning hade gett
ett extra automatiserat lager som fångar det vi missar manuellt.

**Varför vi inte aktiverat det:** Ingen teknisk anledning — det är en
en-klicks-aktivering under Settings → Security. I ett live-projekt hade det
aktiverats från dag ett.

### Environment protection rules

GitHub Environments (Settings → Environments) låter oss kräva manuellt
godkännande innan deploy till produktion — ett "four-eyes principle"-lager
ovanpå CI/CD-automatiken.

Med vår nuvarande pipeline deployas till Railway automatiskt varje gång CI
är grön på `main`. I ett live-projekt med riktiga användare hade vi lagt
till ett godkännandesteg: en person pushar, en annan approvar deploy.

**Varför vi inte implementerat det:** Gruppen är liten och arbetar koordinerat.
Den naturliga gate:en är PR-review + branch protection, vilket vi har.

---

## E2E-tester mot live-miljö

Playwright E2E-tester körs mot live Railway-API:t. Det skapar en strukturell
konflikt med rate limiting: upprepade CI-körningar konsumerar kvoten för
login-endpointen, vilket gör att efterföljande körningar misslyckas — inte för
att koden är fel, utan för att säkerhetsgränsen nåtts.

**Nuvarande lösning:** `|| true` på test-steget — testerna kör alltid och
rapporten laddas upp som artifact, men steget blockerar aldrig merge.

**Rätt lösning i ett live-projekt:** API startas som bakgrundsprocess i
CI-jobbet med `RATE_LIMIT_ENABLED=false`:

```yaml
- name: Build and start API
  working-directory: api
  run: |
    npm run build
    RATE_LIMIT_ENABLED=false node dist/index.js &

- name: Wait for API
  run: npx wait-on http://localhost:3001/api/health --timeout 30000

- name: Run Playwright tests
  working-directory: app
  env:
    VITE_API_BASE_URL: http://localhost:3001
  run: npx playwright test
```

Playwright's inbyggda `webServer`-konfiguration hanterar redan frontend-servern.
Resultatet: deterministiska tester, oberoende av Railway, inga
rate limiting-konflikter.

---

## Röda "Deployments" i GitHub-sidopanelen

GitHub visar röda deployment-markeringar i repots sidopanel. Det beror på en
äldre Railway–GitHub-integration som Andrey kopplade ihop tidigt i projektet.
Den integrationen försöker deploya direkt från GitHub-pushes utan Docker-steget
och failar därför.

Den aktiva deployment-pipelinen är GitHub Actions → GHCR → Railway CLI, som
dokumenteras i [Kurs 3 — Deploy](Kurs3-Deploy). Den gamla integrationen är
inaktiv i praktiken men syns fortfarande i GitHub UI.
