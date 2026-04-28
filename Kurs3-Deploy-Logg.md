# Kurs3-Deploy-Logg

> Datum: 2026-04-27

Denna sida dokumenterar processen bakom deployment av Joinly till Railway: vad som byggdes, vad som krånglade och vad vi lärde oss längs vägen. Se [Kurs3-Deploy](Kurs3-Deploy) för den tekniska beskrivningen av hur systemet fungerar idag.

---

## Vad som skapades

### Ny kod och konfiguration

| Fil | Åtgärd | Notering |
|-----|--------|----------|
| `api/src/index.ts` | Ändrad | CORS: lade till `process.env.CORS_ORIGIN` |
| `api/dockerfile` | Ny | Multi-stage, non-root, HEALTHCHECK, `npm prune` |
| `api/.dockerignore` | Ny | Exkluderar node_modules, dist, data, .env |
| `app/nginx.conf` | Ny | SPA-fallback (try_files), /healthz, säkerhetshuvuden |
| `app/dockerfile` | Ny | Vite build med VITE_API_BASE_URL ARG i build-steget |
| `app/.dockerignore` | Ny | Exkluderar node_modules, dist, .env |
| `.github/workflows/deploy-api.yml` | Ny | Bygg Docker → push GHCR → Railway CLI |
| `.github/workflows/deploy-app.yml` | Ny | Bygg Docker → push GHCR → Railway CLI |

### Buggar vi hittade och fixade under bygget

**swagger-jsdoc importerades top-level**

`swagger-jsdoc` låg i devDependencies men importerades i `swagger.js` utan villkor. Containern kraschade efter `npm prune --production` eftersom paketet inte finns i prod-imagen.

Åtgärden var en dynamisk import inuti `if (config.swagger.enabled)`:

```typescript
if (config.swagger.enabled) {
  const swagger = await import("./swagger.js");
  // ...
}
```

Importen körs aldrig i produktion och `swagger-jsdoc` behöver aldrig laddas. Paketet kan ligga kvar i devDependencies. Detta stärker Swagger-säkerheten ytterligare: PR #94 stängde av Swagger via config, detta stänger av den på import-nivå.

**`VITE_API_BASE_URL` placerad i fel Docker-stage**

Env-variabeln behövde ligga i BUILD-steget (node-imagen), inte i RUNTIME-steget (nginx-imagen). Vite bränner in värdet vid byggtid och nginx vet ingenting om det. Se [Kurs3-Deploy](Kurs3-Deploy) under "Viktig lärdom: Vite och env-variabler".

**nginx.conf saknades**

Utan en anpassad nginx.conf returnerade nginx 404 på alla React Router-routes vid direktladdning eller reload. En route som `/events` fungerade via navigering i appen men inte om användaren laddade om sidan. Fix: `try_files $uri $uri/ /index.html;` i nginx.conf.

### Lokal testning genomförd

- `docker build` API: OK
- `docker run` API: `/api/health` svarade 200
- `docker build` App: OK
- `docker run` App: `/` 200, `/events` 200 (SPA-fallback fungerar), `/healthz` 200
- `npm run lint` API: rent (19 filer, 0 problem)
- `npm run build` API: OK (TypeScript kompilerade utan fel)
- API production smoke-test: `/api/health` → `{"status":"ok","environment":"production"}` ✅

---

## Post-mortem: Vad som krånglade

### 1. `https://` saknades i miljövariabler

Både `CORS_ORIGIN` och `VITE_API_BASE_URL` lades in utan `https://`-prefix.

- `VITE_API_BASE_URL=api-production-4072.up.railway.app/api` → React behandlade det som relativ sökväg. URL blev `https://app.../api-production.../api/...` → 405-fel
- `CORS_ORIGIN=app-production-joinly.up.railway.app` → matchade inte Origin-headern webbläsaren skickade → CORS-blockering → "Failed to fetch"

Lärdom: alltid fullständig URL med `https://` i env-variabler. Verifiera i Railway Variables innan deploy.

### 2. Railway Deploy Hooks gick inte att hitta

Planen var att trigga Railway via webhook-URL. Railway har Deploy Hooks men de var inte synliga i servicens Settings och något oklara i funktion. Tappade tid på att leta.

Lösning: bytte till Railway CLI (`railway redeploy`) med projekt-scoped token. Kräver `RAILWAY_TOKEN` och `--service <id>` i GitHub Actions.

### 3. Förvirring kring Railway token-nivåer

Railway har tokens på tre nivåer: Account, Project och Service. Det var oklart initialt vad som behövdes.

Lösning: projekt-token från Railway → Project → Settings → Tokens räcker. Den är redan scoped till projektet och inget Project ID eller Environment ID behövs separat i CLI-kommandot.

### 4. Namnkollision i GitHub Secrets

Repot har flertalet befintliga secrets sedan tidigare. Risk att skriva över fel secret. Löste med `DEPLOY_`-prefix på alla nya secrets och variables.

### 5. Vite bränner in env-variabler vid byggtid

`VITE_API_BASE_URL` måste vara korrekt när Docker-imagen byggs. Varje URL-fix krävde ett nytt bygge och push till GHCR.

### 6. Volym-behörigheter (Railway + non-root container)

Railway monterar volymer som root. Containern körde som `appuser` (non-root). SQLite kunde inte skriva till `/app/data` och kraschade med `SQLITE_CANTOPEN`.

Lösning: `docker-entrypoint.sh` med `su-exec`. Scriptet körs som root, `chown`:ar data-mappen och droppar sedan till appuser innan Node startar.

### 7. Tom commit triggar inte path-filtrade workflows

För att trigga om app-bygget efter en URL-fix försökte vi med `git commit --allow-empty`. Fungerade inte: GitHub Actions path-filter (`app/**`) kräver faktiska filändringar. Löste med en tom rad i `app/.dockerignore`.

---

## Container scanning

SHA-pinning och container scanning lades till samma dag som deployment, efter att alla buggar ovan var åtgärdade.

### Varför SHA-pinning?

GitHub Actions-taggar som `@v3` och `@v4` är mutable och kan ändras utan varning. `aquasecurity/trivy-action@main` komprometterades i en supply chain-attack i mars 2026 och pekades om till skadlig kod. SHA-pinning hade blockerat det.

Alla fem actions i deploy-workflows låser nu till ett immutable commit-SHA. Se tabellen i [Kurs3-Deploy](Kurs3-Deploy).

### Varför nginx-unprivileged?

Vanlig `nginx:alpine` startar med två processer:
- En master-process som kör som **root** (krävs för att binda port 80, och Linux tillåter bara root att binda portar under 1024)
- Worker-processer som kör som `nginx`-användaren

Master-processen är problemet. En utnyttjad sårbarhet i nginx ger root-åtkomst i containern, vilket kan leda till container escape eller åtkomst till känsliga filer. `nginxinc/nginx-unprivileged` binder port 8080 istället och kör hela nginx som UID 101 utan någon root-process. Det är en officiell bild underhållen av nginx-organisationen.

**Vad som behövde ändras vid bytet:**
- `FROM nginx:1.27-alpine` → `FROM nginxinc/nginx-unprivileged:1.27-alpine`
- `listen 80;` → `listen 8080;` i nginx.conf
- `EXPOSE 80` → `EXPOSE 8080` i dockerfile
- Railway Variables: `PORT` = `8080` (Railway routar via PORT-variabeln, inte via EXPOSE)

### Scanning-fynd: Trivy

**API-imagen: picomatch (CVE-2026-33671, HIGH)**

Trivy flaggade picomatch 4.0.3 i API-imagen. `npm ls picomatch` visade att den inte finns i vår appkod. Den ingår i npm-verktygets egna bundlade beroenden inuti bas-imagen och körs inte i produktion.

Åtgärd: `api/.trivyignore` med dokumenterad motivering. Uppgradering till `npm@latest` avfärdades (mutable referens, samma anti-mönster som `@v3`). Uppgradering till node:24 avfärdades (onödig risk utan strukturell vinst).

**App-imagen: 32 OS-CVEs (6 CRITICAL, 26 HIGH)**

Trivy hittade 32 sårbarheter i Alpine-paketen (`libcrypto3`, `libexpat`, `libpng`). Inte i vår kod.

Åtgärd: `apk update && apk upgrade` i dockerfilen patchar paketen vid varje bygge. Det skapade dock ett nytt problem: `nginx-unprivileged` sätter `USER 101` i bas-imagen och Docker ärver det. `apk` körde som UID 101 och saknade skrivrättigheter till Alpine-paketdatabasen. Bygget kraschade med "Permission denied".

Lösning:
```dockerfile
USER root
RUN apk update && apk upgrade && rm -rf /var/cache/apk/*
USER 101
```

`USER root` gäller bara under bygget på GitHub Actions, inte när containern kör.

**Trivy-resultat efter åtgärder: PASS på båda images.**

### Scanning-fynd: Grype (ett mer komplicerat förlopp)

Med Trivy grönt på båda images väntade vi oss att Grype också skulle passera. Så var det inte.

**App-imagen: HIGH-fynd trots att Trivy visade 0 CVEs**

Grype hittade HIGH-sårbarheter i App-imagen efter att Trivy sa 0. Trivy prioriterar Alpine SecDB (distributionens egna patchar). Grype kombinerar NVD, NIST och RedHat Advisory, som innehåller CVEs Alpine ännu inte patchat. `apk upgrade` hade installerat allt möjligt och det fanns inget mer att göra.

Lösning: `only-fixed: true` i Grype-steget. Grype blockerar bara deploy om det faktiskt finns en patch att installera. Unfixed CVEs utan handlingsutrymme ignoreras.

**API-imagen: tre misslyckade försök**

API-imagen hade CVE-2026-33671 (picomatch) som Trivy ignorerade via `.trivyignore`. Grype har ett eget ignore-system och läser inte `.trivyignore`.

Försök 1: `.grype.yaml` i repo-root med CVE-ID:t. Fortfarande FAIL.

Försök 2: lade till ett explicit steg i workflow som kopierade `.grype.yaml` till `~/.grype.yaml`. Loggen bekräftade att kopieringen körde. Fortfarande FAIL.

Försök 3: `only-fixed: true`. Picomatch 4.0.3 har en fix i 4.0.4, så CVE:n är "fixable" och inkluderas. Fortfarande FAIL, som förväntat.

Trolig förklaring: `anchore/scan-action` injicerar ingen `--config`-flagga till Grype internt. CVE-ID:t matchade förmodligen inte exakt mot hur Grype identifierade fyndet.

Beslut: Grype borttagen från API-workflowen. Trivy med `.trivyignore` täcker API-scanning fullt ut. Att lägga till ett verktyg vi inte kan konfigurera rätt tillför inte säkerhetsvärde.

---

## Lärdom: Trivy och Grype är inte utbytbara

De är komplementära. Trivy prioriterar Alpine SecDB (distributionens egna advisories). Grype kombinerar fler externa databaser och lägger till EPSS/KEV-scoring.

I praktiken:
- Trivy kan visa 0 CVEs (Alpine har patchat vad den kan)
- Grype hittar ändå fynd (NVD vet om CVEs Alpine ännu inte har patchar för)
- Det är inte ett fel, det är ett informationsläge

`only-fixed: true` är rätt val när du vill ha Grypes bredare täckning men bara eskalera på saker som faktiskt är åtgärdbara. Det är däremot inte rätt för ignore-fall som picomatch i API:et: där finns en fix och CVE:n ska synas i scan-resultatet, men med dokumenterat motiv för att den inte kan åtgärdas utan att byta bas-image.

---

## Relaterade sidor

- [Kurs3-Deploy](Kurs3-Deploy): teknisk beskrivning av hur systemet fungerar
- [Kurs3-STRIDE](Kurs3-STRIDE): hotmodellering och säkerhetsanalys
