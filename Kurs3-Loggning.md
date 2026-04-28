# Pino-loggning i Joinly API

> PR #93 — merged 2026-04-18
> Åtgärdar [STRIDE](https://github.com/andrey-prokhorov/joinly/wiki/Kurs3-STRIDE) R1 (Repudiation) — identifierat i hotmodelleringen som högprioriterat hot
> Uppdaterad 2026-04-28: lagt till Railway Log Explorer-avsnitt med verifierad söksyntax och exempel från produktion

---

## Vad loggas — snabbsummering

| Händelse | Nivå | Fält som loggas |
|----------|------|-----------------|
| Misslyckad inloggning — email finns inte | `warn` | event, reason: `user_not_found`, path, method, ip |
| Misslyckad inloggning — fel lösenord | `warn` | event, reason: `invalid_password`, userId, path, method, ip |
| Lyckad inloggning | `info` | event, userId, role, path, method, ip |
| Logout | `info` | event, userId, path, method, ip |
| ACL-avslag 401 (ej inloggad) | `warn` | event, reason: `unauthenticated`, path, method, ip |
| ACL-avslag 403 (inloggad, saknar behörighet) | `warn` | event, reason: `forbidden`, userId, path, method, ip |
| Alla HTTP-requests | `info` | method, url, ip, statusCode, responseTime |
| Serverfel (5xx) | `error` | event, felmeddelande, stack trace, path, method, ip |

**Loggas aldrig:** lösenord, JWT-tokens, request body, cookies, e-postadresser.

**Filtreras bort:** `/api/health` och OPTIONS-requests (CORS preflight).

---

## Vad som är gjort: komplett lista

Issue #1 (`feat(logging): implementera Pino-loggning i API`) är implementerad och testad.

### Ny fil: `api/src/logger.ts`
Central pino-instans som exporteras och används i hela API:et.
- Dev: färgad, läsbar terminal-output via pino-pretty
- Produktion: strukturerad JSON (redo för log-aggregatorer)
- Konfigurerbar log-level via `LOG_LEVEL`-miljövariabel

### Uppdaterad: `api/src/index.ts`
- Lade till `pino-http` middleware som loggar alla HTTP-requests automatiskt
- Tog bort den gamla handgjorda `requestLogger` (console.log)
- Konfigurerat med säkerhets- och GDPR-principer (se nedan)

### Uppdaterad: `api/src/routes/auth.ts`
Explicit säkerhetsloggning på fyra punkter:
- `login_failed` med `reason: "user_not_found"` (emailen finns inte)
- `login_failed` med `reason: "invalid_password"` (fel lösenord)
- `login_success` (lyckad inloggning med userId och roll)
- `logout` (utloggning med userId)

### Uppdaterad: `api/src/middleware/acl.ts`
Explicit säkerhetsloggning när åtkomst nekas:
- `acl_denied` med `reason: "unauthenticated"` (ingen token, 401)
- `acl_denied` med `reason: "forbidden"` (inloggad men saknar behörighet, 403)

---

## Var hamnar loggarna?

Pino skriver all output till **stdout** (standardutdata). Applikationen sparar ingenting till fil eller databas, det är plattformens ansvar att fånga upp loggarna. Detta följer [12-factor app](https://12factor.net/logs)-principen för moderna molnapplikationer.

| Miljö | Hur loggarna nås |
|-------|-----------------|
| Lokal dev | Direkt i terminalen (färgad output med `LOG_PRETTY=true`) |
| Docker | `docker logs <container-namn>` |
| Railway | Log Explorer under Observability-fliken (se nedan) |
| Vercel / AWS m.fl. | Plattformens inbyggda loggvy fångar stdout automatiskt |

**Kopplingen till Docker:**
När vi kör API:et i en Docker-container fångar Docker automatiskt all stdout från containern. Det innebär att Pino-loggarna finns tillgängliga utan någon extra konfiguration, vi behöver inte montera volymer eller installera extra agenter. En fil inne i containern vore fel väg: containrar är kortlivade och filer raderas vid omstart eller redeploy.

I ett mer avancerat produktionssystem kopplar man loggarna vidare till ett centraliserat log-aggregeringsverktyg. Se avsnittet **Produktionsvision** längre ned för en genomtänkt setup vi skulle implementera om projektet gick skarpt.

---

## Railway Log Explorer — verifierat i produktion

> Verifierat 2026-04-28 mot live-miljön på Railway.

Railway har två loggvyer — de ser olika ut och används till olika saker:

| Vy | Var | Vad visas |
|----|-----|-----------|
| Projektvyn | Klicka på en service | Förenklad textvy. Pino-rader visas som `"request completed"` — inga sökbara fält. |
| **Log Explorer** | Observability-fliken → Log Explorer | Full JSON med sökbara fält. Det är detta som är användbart för incidentutredning. |

**Pinos fält hamnar under `attributes` i Railway** och söks med syntaxen `@fältnamn:värde`.

### Användbara filter

| Filter | Vad det visar |
|--------|---------------|
| `@event:login_failed` | Misslyckade inloggningsförsök |
| `@event:login_success` | Lyckade inloggningar |
| `@event:acl_denied` | Behörighetsvägran (403) |
| `@event:server_error` | Ohanterade serverfel (500) |
| `@httpStatus:429` | Rate limit nådd |
| `@ip:1.2.3.4` | Alla requests från en specifik IP |

Filter kan kombineras: `@event:login_failed @ip:1.2.3.4`

### Exempel: sökning på `@event:login_success`

En träff ser ut så här i Log Explorer:

```json
{
  "message": "",
  "severity": "info",
  "attributes": {
    "ip": "157.52.122.39",
    "service": "joinly-api",
    "event": "login_success",
    "userId": "584c2e8d-061a-42d8-a3bf-8649e0f69680",
    "role": "user",
    "path": "/api/auth/login",
    "method": "POST",
    "level": "info"
  },
  "timestamp": "2026-04-28T08:12:31.827474034Z"
}
```

Fälten `event`, `ip`, `userId` och `role` är exakt de fält vi lade till explicit i `auth.ts` och `acl.ts`. Det bekräftar att loggdesignen fungerar som tänkt i produktion.

**Loggar rensas inte vid redeploy.** Varje deployment behåller sina egna loggar inom retentionsfönstret (7 dagar på Hobby-plan). Det går att gå tillbaka och undersöka ett krasch-deploy även efter att man redan rullat tillbaka till en fungerande version.

---

## Exempel från terminalen

**En lyckad inloggning + sidladdning ser ut så här:**
```
INFO: { event: "login_success", userId: "dc63302e-...", role: "user", ip: "::1" }
INFO: request completed { req: { method: "POST", url: "/api/auth/login" }, res: { statusCode: 200 }, responseTime: 261 }
INFO: request completed { req: { method: "GET", url: "/api/auth/me" }, res: { statusCode: 304 }, responseTime: 2 }
```

**En obehörig åtkomst:**
```
WARN: { event: "acl_denied", reason: "unauthenticated", path: "/api/events", method: "GET", ip: "::1" }
INFO: request completed { req: { method: "GET", url: "/api/events" }, res: { statusCode: 401 }, responseTime: 5 }
```

**Fel lösenord:**
```
WARN: { event: "login_failed", reason: "invalid_password", userId: "dc63302e-...", ip: "::1" }
INFO: request completed { req: { method: "POST", url: "/api/auth/login" }, res: { statusCode: 401 }, responseTime: 219 }
```

---

## Loggningsprinciper vi följer

**Loggas automatiskt per HTTP-request (pino-http):**
```
method, url, ip, statusCode, responseTime
```

**Loggas explicit vid säkerhetshändelser:**
```
event, reason, userId (om känd), path, method, ip
```

**Loggas ALDRIG:**
- Lösenord
- JWT-tokens (`Authorization`-header redactad)
- Request body (redactad)
- Cookies
- E-postadresser (bara userId används)

**Filtreras bort (brus):**
- `/api/health` (körs konstant av CI/CD, inget säkerhetsvärde)
- `OPTIONS`-requests (CORS preflight från webbläsaren)

---

## Varför detta är viktigt för kursen

Denna implementation adresserar **STRIDE R1 (Repudiation)** från vår hotmodellering:

> "En angripare kan utföra skadliga handlingar (misslyckade inloggningar, obehöriga åtkomstförsök) utan att lämna spår."

Nu lämnar alla sådana försök spår i loggarna. Loggarna innehåller tillräcklig information för att utreda ett intrång men aldrig lösenord, tokens eller personuppgifter. Det innebär att även om loggarna hamnar i fel händer avslöjar de inte känslig data (**STRIDE I1, Information Disclosure**).

I ett riktigt produktionssystem kan ett larmsystem nu trigga på mönster som:
- Många `login_failed` från samma IP (brute force-attack)
- Många `acl_denied` från samma userId (behörighetsprobning)

---

## Testat och verifierat

Newman-testsviten kördes efter implementationen:

| Samling | Requests | Assertions | Resultat |
|---------|----------|------------|----------|
| auth | 15 | 32 | ✅ |
| events | 27 | 68 | ✅ |
| registrations | 13 | 24 | ✅ |
| acl | 8 | 12 | ✅ |
| users | 1 | 1 | ✅ |
| myevents | 13 | 29 | ✅ |
| health | 1 | 2 | ✅ |
| sql-injection | 14 | 39 | ✅ |
| **Totalt** | **92** | **207** | **0 fel** |

---

## Vad som behöver göras

**Inget behöver ändras.** Loggningen är isolerad och befintliga routes och components påverkas inte.

Om vi vill logga något specifikt i andra routes eller middleware, importera logger så här:
```typescript
import logger from "../logger.js"

// Säkerhetshändelse (misslyckad, varning)
logger.warn({ event: "something_failed", reason: "why", userId, ip: req.ip })

// Normal händelse (lyckad)
logger.info({ event: "something_happened", userId, ip: req.ip })
```

**Miljövariabler:**
- `LOG_LEVEL` (valfri, default är `"info"`, sätt `"debug"` för mer verbose output)
- `LOG_PRETTY=true` (aktiverar färgad terminal-output i dev, kräver pino-pretty i devDependencies, sätt aldrig i produktion)

---

## Produktionsvision: extern loggstreaming

Pino skriver all output till stdout. Det är ett medvetet val enligt [12-factor app](https://12factor.net/logs)-principen: applikationen ansvarar inte för att spara eller vidarebefordra loggar, det är plattformens och infrastrukturens ansvar. Konsekvensen är att loggarna kan kopplas till valfritt externt verktyg utan att applikationskoden ändras.

Det finns två tydliga nivåer att välja på beroende på behov:

**Alternativ 1: Lättviktig Pino-transport**

En enkel Node-process kan konsumera Pino-strömmen från stdout och skicka vidare utvalda händelser som Discord- eller Slack-notiser, e-post, eller webhooks. Vi har byggt ett sådant verktyg och testat mönstret. Det kräver inga extra containers, ingen databas och ingen löpande infrastruktur. Rätt för mindre projekt och snabb iteration.

```
Railway (API stdout) ──► pino-transport-script ──► Discord webhook
                              (filter på warn/error-events)
```

**Alternativ 2: [Loki](https://github.com/grafana/loki) → Grafana → Discord**

Full log-aggregeringsstack för sökbarhet, historik och avancerade larmregler. Mer att driftsätta men ger LogQL-baserade realtidslarm och ett sökbart loggarkiv.

---

## Produktionsvision: Pino → Loki → Grafana → Discord

Om Joinly gick skarpt i produktion skulle vi utöka loggningen med ett centraliserat log-aggregeringssystem. Pino stödjer flera mål samtidigt via transports -- stdout (som idag) och ett externt verktyg kan köras parallellt utan prestandapåverkan.

### Arkitektur

```
Railway                          VPS                           Discord
┌──────────────┐                 ┌──────────────────┐         ┌────────┐
│ Node API     │                 │ Loki             │         │        │
│  + pino      │──── HTTPS ─────►│  (logglagring)   │         │        │
│              │     push        │                  │         │        │
│  stdout ────►│ Railway logvy   └────────┬─────────┘         │ #larm  │
└──────────────┘                          │                   │        │
                                          ▼                   │        │
                                 ┌──────────────────┐         │        │
                                 │ Grafana          │────────►│        │
                                 │  - loggsök UI    │ webhook │        │
                                 │  - larmregler    │         └────────┘
                                 └──────────────────┘
```

### Komponenter

**På Railway (befintlig miljö)**

Pino konfigureras med två mål via `pino`-transports:

```typescript
const logger = pino({
  transport: {
    targets: [
      { target: "pino-pretty", options: { destination: 1 } },
      {
        target: "pino-loki",
        options: {
          host: "https://loki.example.com",
          basicAuth: { username: "joinly", password: process.env.LOKI_PASSWORD },
          labels: { app: "joinly-api", env: "production" },
        },
      },
    ],
  },
});
```

`pino-loki`-transporten hanterar batching, retry och buffring -- nätverksfel mot [Loki](https://github.com/grafana/loki) påverkar inte applikationens prestanda.

**På VPS**

Två containers bakom en reverse proxy (t.ex. Traefik/Nginx) med TLS och egna subdomäner:

- **[Loki](https://github.com/grafana/loki)** -- tar emot, lagrar och indexerar loggarna. Filsystem-lagring, en container.
- **Grafana** -- UI för att söka loggar + motor som kör larmregler. En container.

[Loki](https://github.com/grafana/loki) skyddas med Basic Auth.

### Larmflöde

Grafana kör LogQL-frågor mot [Loki](https://github.com/grafana/loki) på schema (t.ex. var 30:e sekund). Exempel på larmvillkor:

- Fler än 10 `login_failed` från samma IP på 5 minuter -- möjlig brute force
- Fler än 3 st 5xx-fel på 1 minut -- server i problem
- Upprepade `acl_denied` från samma userId -- möjlig behörighetsprobning

När villkor uppfylls skickar Grafana en Discord-webhook direkt via inbyggd alerting.

### Varför detta inte är byggt nu

Scope och tid. Pino till stdout är implementerat och fungerar. [Loki](https://github.com/grafana/loki)/Grafana-stacken är en extra container-setup som tillför inget nytt för applikationens funktionalitet inom ramen för kursen. Arkitekturen är genomtänkt och redo att implementeras.

---

## Koppling till kurskrav

Från checklistan (sektion 9 -- Loggning & monitoring):

| Checklistpunkt | Status | Lösning |
|---|---|---|
| Loggar finns för det vi vill bevaka | Implementerat | Pino JSON-loggning |
| Grundläggande monitoring/health finns | Implementerat | `/api/health` + Uptime Kuma |
| Vi vet hur vi märker att något gått fel | Implementerat | Uptime Kuma med Discord-alert |
| Rapporter/larm på applikationsnivå | Vision dokumenterad | Pino → Loki → Grafana → Discord |

Från checklistan:
- [x] **Strukturerad loggning (Pino) finns i koden** ← klar
- [x] **Säkerhetshändelser loggas** (login, ACL-avslag) ← klar
- [x] **GDPR-hänsyn i loggning** (inga lösenord/tokens/emails) ← klar
- [x] **Vi vet hur vi märker att något gått fel** (Uptime Kuma + produktionsvision) ← klar
