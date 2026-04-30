# Kurs3-Deploy

> Senast uppdaterad: 2026-05-27

> **Se även [[Kurs3-Deploy-Logg]]** för löpande dokumentation av deployment-processen: utmaningar, lösningar och reflektioner längs vägen.

> **Registrering är stängd** i live-miljön. `REGISTRATION_ENABLED=false` är satt i Railway som skydd mot obehöriga och trafik/kostnader. Testinloggning bifogas vid inlämningen.

## Deployment: Joinly på Railway

Joinly driftsätts på [Railway](https://railway.app) via Docker-containers med automatisk CI/CD-pipeline kopplad till GitHub.

### Varför Railway?

Vi utvärderade flera alternativ och valde Railway av följande skäl:

| Kriterium | Railway | Fly.io | Azure/Heroku |
|-----------|---------|--------|--------------|
| Docker-stöd | Direkt, utan extra lager | Ja | Ja, men mer konfiguration |
| Persistent lagring (SQLite) | Railway Volumes, enkelt | Volumes finns men mer setup | Komplicerat för SQLite |
| HTTPS | Automatiskt, ingen konfiguration | Automatiskt | Kräver certifikatkonfiguration |
| CI/CD-integration | Railway CLI, fungerar i GitHub Actions | Fly CLI, liknande | Mer konfiguration |
| Abstraktionsnivå | Rätt nivå för projektet | Liknande | För tungt för ett demoprojekt |

**Avgörande faktorer:**
- **SQLite + volymer**: Railway Volumes gav persistent lagring för SQLite utan att vi behövde byta databas eller hantera separata databastjänster.
- **Ingen SSL-konfiguration**: Railway terminerar TLS automatiskt. Vi behövde inte hantera certifikat eller HTTPS-konfiguration i containern.
- **Railway CLI i pipeline**: `railway redeploy` fungerar enkelt som ett steg i GitHub Actions med ett projekt-scopat token. Inget komplext deployment-API att lära sig.
- **Projektnivå**: För ett demoprojekt med en SQLite-databas och två services är Railway rätt abstraktionsnivå. Azure eller GCP hade gett mer kraft men krävt avsevärt mer konfigurationstid utan att tillföra värde för kursen.

Railway Deploy Hooks finns dokumenterade men är troligen begränsade till Pro-planen. Vi kör Hobby-planen och knappen finns inte i UI:t. Vi löste det med `railway redeploy` via CLI i CI, vilket fungerar lika bra i praktiken. Se [Kurs3-Deploy-Logg](Kurs3-Deploy-Logg) för detaljer.

### Arkitektur

```
Användare (webbläsare)
        │
        ▼
┌─────────────────────────┐      ┌──────────────────────────┐
│  App-service (Railway)  │      │  API-service (Railway)   │
│  nginx-unprivileged     │      │  node:22-alpine          │
│  Vite-bygge (statisk)   │◄────►│  Express 5 + SQLite      │
│  Port 8080              │ API  │  Port 3001               │
│  SPA-fallback           │ calls│  JWT-auth, rate limiting │
└─────────────────────────┘      └──────────────────────────┘
        │                                    │
        │ HTTPS (Railway terminerar)         │ Railway Volume
        │                                    │ /app/data/joinly.db
        ▼
  Publika URLs:
  app:  https://app-production-joinly.up.railway.app
  api:  https://api-production-4072.up.railway.app
```

**Vad betyder "Railway terminerar" i diagrammet?**
HTTPS-trafiken krypteras hela vägen från webbläsaren till Railways edge. Där dekrypterar Railway anslutningen (TLS-terminering) och skickar vidare plain HTTP internt till containern. Containern behöver alltså inte hantera SSL-certifikat eller HTTPS-konfiguration alls. Railway sköter det automatiskt med egna certifikat.

**Varför publika URLs (inte interna)?**
App-servicen är en React SPA. Nginx serverar bara statiska filer; JavaScript-bundelln laddas ner till användarens webbläsare och kör där. API-anropen görs från webbläsaren, ut på internet. Webbläsaren har ingen tillgång till Railwys interna DNS, så `*.railway.internal`-adresser går inte att nå därifrån.

Det rätta alternativet är att låta nginx i App-containern proxya `/api/`-anrop till API:ts interna Railway-adress. Nginx kör inuti Railway-nätverket och når `api.railway.internal` utan problem. `VITE_API_BASE_URL` sätts till den relativa sökvägen `/api`, API-servicen kan stängas till privat (inte publikt exponerad) och URL:en exponeras aldrig i JavaScript-koden. Railway-dokumentationen beskriver samma mönster med Caddy, men nginx klarar det med ett enkelt `location`-block i `nginx.conf`.

Vi valde att hålla det enkelt och använde publik URL istället. Det fungerar men är inte arkitekturellt korrekt: API:t måste vara publikt nåbart och URL:en syns i JavaScript-bundelln.

---

## Docker-setup

### API (Node.js/Express)

`api/dockerfile` (multi-stage):

```
Stage 1 (build):  node:22-alpine
  - npm ci                    (installerar alla dependencies)
  - npm run build             (TypeScript → dist/)
  - npm prune --production    (tar bort devDependencies → halverar imagen)

Stage 2 (runtime): node:22-alpine
  - su-exec installeras       (för privilege drop vid volym-behörighet)
  - appuser/appgroup skapas   (non-root user)
  - kopierar: dist/, node_modules/, package.json från stage 1
  - HEALTHCHECK via wget      (Railway och Docker kan övervaka hälsostatus)
  - ENTRYPOINT: docker-entrypoint.sh
```

**Varför `docker-entrypoint.sh` och inte `USER appuser`?**
Railway monterar volymer som root. Om containern startar direkt som `appuser` kan den inte skriva till `/app/data` (volumens mount-punkt). Lösningen: entrypoint-scriptet körs som root, `chown`:ar data-mappen, och droppar sedan till appuser via `su-exec` innan Node startas.

```sh
#!/bin/sh
set -e
mkdir -p /app/data
chown appuser:appgroup /app/data
exec su-exec appuser "$@"
```

### App (React/Vite)

`app/dockerfile` (multi-stage):

```
Stage 1 (build):  node:22-alpine
  - npm ci
  - ARG VITE_API_BASE_URL     (måste sättas vid BUILD-tid, inte runtime!)
  - npm run build             (Vite bränner in URL-värdet i JS-bundelln)

Stage 2 (runtime): nginxinc/nginx-unprivileged:1.27-alpine
  - USER root (tillfälligt, apk kräver root för paketdatabasen)
  - apk update && apk upgrade  (patchar Alpine OS-sårbarheter)
  - USER 101 (tillbaka till nginx-användaren)
  - kopierar dist/ → /usr/share/nginx/html
  - kopierar nginx.conf
  - EXPOSE 8080
  - HEALTHCHECK via wget på port 8080
```

**Varför en anpassad nginx.conf?**
React Router hanterar routing klientsidan. Utan `try_files` returnerar nginx 404 när användaren laddar om sidan direkt på en route som `/events`. Nginx.conf tillhandahåller också `/healthz`-endpoint för HEALTHCHECK och säkerhetshuvuden.

**Varför `nginx-unprivileged` och inte vanlig `nginx`?**
Vanlig `nginx:alpine` har alltid en root master-process (krävs för att binda port 80, och Linux tillåter bara root under 1024). Om en angripare utnyttjar nginx-processen får de root i containern. `nginxinc/nginx-unprivileged` binder port 8080 istället och kör hela nginx som UID 101, utan någon root-process.

**Varför `USER root` i dockerfilen?**
`nginx-unprivileged` sätter `USER 101` redan i bas-imagen. Docker ärver det, vilket innebär att `apk upgrade` kör som UID 101 och saknar skrivrättigheter till Alpine-paketdatabasen. Bygget kraschade med "Permission denied". Lösningen är ett tillfälligt byte:

```dockerfile
USER root
RUN apk update && apk upgrade && rm -rf /var/cache/apk/*
USER 101                         ← tillbaka till non-root
CMD ["nginx", "-g", "daemon off;"]
```

`USER root` gäller bara under bygget på GitHub Actions, inte när containern kör. Den körande processen i produktion har aldrig root. Non-root-kravet är uppfyllt.

**Viktig lärdom: Vite och env-variabler**
`VITE_API_BASE_URL` måste ha korrekt värde med `https://` *innan* `npm run build` körs. Värdet bränns in i JavaScript-koden vid byggtid. Runtime-värden ignoreras av webbläsaren. Varje ändring av URL:en kräver ett nytt Docker-bygge.

### .dockerignore

Båda services har `.dockerignore` som exkluderar:
- `node_modules/` (installeras från scratch i containern)
- `dist/` (byggs i build-steget)
- `data/` (SQLite-filen, aldrig i imagen)
- `.env` (hemligheter, aldrig i imagen)

---

## CI/CD-pipeline

### Översikt

Deploy-workflowsen (`deploy-api.yml`, `deploy-app.yml`) triggas vid push till `main`. Branch protection kräver att alla ändringar går via PR och att CI (lint, build, tester) är grön innan merge. Deploy sker alltså automatiskt efter en godkänd och mergad PR.

```
PR skapad → CI kör (lint, build, tester, Copilot review)
    │
    └── Merge till main
            │
            ├── paths: api/** → Deploy API workflow
            └── paths: app/** → Deploy App workflow

Varje workflow:
  1. Checkout kod
  2. Logga in på GHCR (GitHub Container Registry)
  3. Bygg Docker-image (multi-stage)
  4. Pusha image till GHCR med SHA-tag + :latest
  5. Trivy scan         ← blockerar deploy vid CRITICAL/HIGH (båda workflows)
  6. Grype scan         ← blockerar deploy vid CRITICAL/HIGH (App-workflow, only-fixed)
  7. railway redeploy --service <id>

Grype körs bara i App-workflowen. Se avsnittet om container scanning för förklaring.
```

### Image-registry: GHCR

Images publiceras till GitHub Container Registry:
- `ghcr.io/andrey-prokhorov/joinly/api:latest`
- `ghcr.io/andrey-prokhorov/joinly/api:<git-sha>`
- `ghcr.io/andrey-prokhorov/joinly/app:latest`
- `ghcr.io/andrey-prokhorov/joinly/app:<git-sha>`

SHA-taggen gör varje bygge unikt och spårbart. Railway vet exakt vilken image-version som är deployad.

### GitHub Secrets och Variables

| Nyckel | Typ | Var det används |
|--------|-----|-----------------|
| `DEPLOY_RAILWAY_PROJECT_TOKEN` | Secret | Railway CLI-autentisering |
| `DEPLOY_RAILWAY_SERVICE_API_ID` | Variable | Identifierar API-servicen vid redeploy |
| `DEPLOY_RAILWAY_SERVICE_APP_ID` | Variable | Identifierar App-servicen vid redeploy |
| `DEPLOY_VITE_API_BASE_URL` | Variable | Bygger in API-URL i React-bundelln |

`DEPLOY_`-prefix används för att undvika namnkollision med teamets befintliga secrets.

### Railway CLI-triggering

Istället för Railway Deploy Hooks (troligen begränsade till Pro-planen, inte tillgängliga på Hobby) används Railway CLI:

```yaml
- name: Trigga Railway-deploy
  env:
    RAILWAY_TOKEN: ${{ secrets.DEPLOY_RAILWAY_PROJECT_TOKEN }}
  run: npx --yes @railway/cli@latest redeploy --service ${{ vars.DEPLOY_RAILWAY_SERVICE_API_ID }} --yes
```

**Token-nivåer i Railway:**
- Project-scoped token (från Railway → Project → Settings → Tokens) räcker.
- Account-token ger för bred access, vilket är onödigt.
- Service ID hämtas från Railway → Project → API-service → Settings.

---

## Container scanning

### SHA-pinning av GitHub Actions

Alla actions i deploy-workflows låser till ett immutable commit-SHA istället för taggar som `@v4`:

```yaml
# Utan SHA-pinning (osäkert, taggen kan ändras av vem som helst):
uses: actions/checkout@v4

# Med SHA-pinning (säkert, pekar på en oföränderlig commit):
uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd  # v6.0.2
```

**Varför?** `aquasecurity/trivy-action@main` komprometterades i en supply chain-attack mars 2026. Den mutable taggen pekades om till skadlig kod. Med SHA-pinning hade det inte påverkat oss.

| Action | SHA | Version |
|--------|-----|---------|
| `actions/checkout` | `de0fac2e4500dabe0009e67214ff5f5447ce83dd` | v6.0.2 |
| `docker/login-action` | `4907a6ddec9925e35a0a9e82d7399ccc52663121` | v4.1.0 |
| `docker/build-push-action` | `bcafcacb16a39f128d818304e6c9c0c18556b85f` | v7.1.0 |
| `aquasecurity/trivy-action` | `ed142fd0673e97e23eac54620cfb913e5ce36c25` | v0.36.0 |
| `anchore/scan-action` (Grype) | `e1165082ffb1fe366ebaf02d8526e7c4989ea9d2` | v7.4.0 |

### Trivy och Grype: hur de fungerar och varför de kan vara oense

Vi kör Trivy i båda workflows och Grype som ett extra lager i App-workflowen. Tanken är defense in depth på verktygsnivå: Trivy och Grype tittar på olika databaser och kompletterar varandra. Grype testades även för API-workflowen men fick tas bort; se "Grype för API: fungerade inte, borttagen" nedan.

**Trivy** använder Alpine's egna säkerhetsdatabas (Alpine SecDB). Den speglar exakt vilka patchar Alpine officiellt har releasetat och är snabb och precis för Alpine-baserade images.

**Grype** kombinerar NVD (National Vulnerability Database), NIST, RedHat Advisory och fler källor. Den är bredare men känner till CVEs som Alpine ännu inte har patchar för.

**Konsekvensen:** samma image kan ge 0 CVEs i Trivy och HIGH i Grype. Det är inte ett fel; det beror på att de tittar på olika databaser. Grype ser vad som är känt i världen, Trivy ser vad Alpine faktiskt har patchat.

### Scanning-fynd och hur vi löste dem

**API-imagen: picomatch (CVE-2026-33671, HIGH)**

Trivy flaggade picomatch 4.0.3 i API-imagen. `npm ls picomatch` visade att den inte finns i vår appkod. Den ingår i npm-verktygets egna bundlade beroenden inuti bas-imagen, inte i vår production-kod. Npm körs inte i produktion.

Lösning: `api/.trivyignore` med dokumenterad motivering. Vi bytte inte till `npm@latest` (mutable referens, samma anti-mönster som `@v3`) och uppgraderade inte till node:24 (onödig risk utan strukturell vinst).

**App-imagen: Alpine OS-CVEs (6 CRITICAL, 26 HIGH)**

Trivy hittade 32 sårbarheter i Alpine-paketen (`libcrypto3`, `libexpat`, `libpng`). Lösning: `apk update && apk upgrade` i dockerfilen patchar paketen vid varje bygge. Se avsnittet om `nginx-unprivileged` ovan för varför det krävde `USER root`-trick.

**Grype för App: fynd trots att Trivy sa 0**

Efter `apk upgrade` sa Trivy 0 CVEs. Grype hittade ändå HIGH. Orsak: Grype's databaser (NVD/NIST) innehåller CVEs som Alpine ännu inte har paketfixar för. `apk upgrade` hade redan installerat allt möjligt, inget mer att göra.

Lösning: `only-fixed: true` i Grype-steget. Det innebär att Grype bara blockerar deploy om det finns en faktisk patch att installera. Unfixed CVEs utan handlingsutrymme ignoreras.

**Grype för API: fungerade inte, borttagen**

Grype läser inte `.trivyignore`. Den har ett eget ignore-system via `.grype.yaml`. Vi testade tre sätt att få det att fungera med `anchore/scan-action`:
1. `.grype.yaml` i repo-root
2. Kopiera till `~/.grype.yaml` som workflow-steg
3. `only-fixed: true` (fungerar inte, picomatch 4.0.4 finns som fix och inkluderas)

Alla tre misslyckades. Actionen verkar inte skicka med config-flaggan till Grype internt. Beslut: Grype borttagen från API-workflowen. Trivy med `.trivyignore` täcker API-scanning fullt ut.

### Slutkonfiguration

| Image | Trivy | Grype | Status |
|-------|-------|-------|--------|
| API (`node:22-alpine`) | ✅ `exit-code: 1`, `.trivyignore` | Borttagen | PASS |
| App (`nginx-unprivileged:1.27-alpine`) | ✅ `exit-code: 1` | ✅ `only-fixed: true` | PASS |

Pipeline blockerar deploy om antingen Trivy eller Grype hittar CRITICAL/HIGH med tillgänglig fix.

---

## Railway-konfiguration

### API-service: miljövariabler

| Variabel | Värde |
|----------|-------|
| `NODE_ENV` | `production` |
| `JWT_SECRET` | Genererad med `openssl rand -base64 32` |
| `SEED_USER_PASSWORD` | Starkt lösenord (inga `!` eller `@`, kraschar i bash) |
| `RATE_LIMIT_ENABLED` | `true` |
| `REGISTRATION_ENABLED` | `false` (stänger signup utan kodändring, default `true`) |
| `PORT` | `3001` |
| `CORS_ORIGIN` | App-servicens publika URL (med `https://`) |

### API-service: volym

- Mount path: `/app/data`
- SQLite-filen ligger på `/app/data/joinly.db`
- Överlever redeploys. Railway bevarar volym-data.

### Viktiga lärdomar

1. **Alltid `https://`** i miljövariabler. Saknas protokollet tolkar React/nginx det som relativ sökväg, vilket ger fel URL.
2. **CORS_ORIGIN måste matcha exakt** det Origin-värde webbläsaren skickar (inkl. `https://`).
3. **`VITE_API_BASE_URL` kräver nytt bygge** vid varje ändring. Det räcker inte att uppdatera Railway-variabeln. Det rätta alternativet är nginx-proxy mot `api.railway.internal` med relativ URL `/api` — då försvinner beroendet av publik API-URL helt.
4. **Volym-behörighet**: Railway monterar som root → `docker-entrypoint.sh` + `su-exec` krävs för non-root containers med SQLite.
5. **Tom commit triggar inte path-filter**: `git commit --allow-empty` fungerar inte med `paths:`-filter i GitHub Actions. Lägg till en riktig filändring (t.ex. blank rad i `.dockerignore`).
6. **Railway PORT-variabeln styr routingen** (inte `EXPOSE` i Dockerfilen). Vid bytet till `nginx-unprivileged` (port 8080) måste `PORT` uppdateras manuellt i Railway Variables. Containern startade och nginx lyssnade rätt, men Railway hittade den inte förrän variabeln ändrades till `8080`.

---

## Relaterade sidor

- [Kurs3-STRIDE](Kurs3-STRIDE): hotmodellering och säkerhetsanalys
- [Kurs3-Loggning](Kurs3-Loggning): Pino strukturerad loggning
- [Kurs3-Rate-Limiting](Kurs3-Rate-Limiting): rate limiting på write-endpoints
