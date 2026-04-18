# Loggning & Övervakning — Kurs 3 (Slutprojekt)

> Skapad: 2026-04-18  
> PR: #93 (`feature/pino-logging`)  
> Underlag för rapport avsnitt 8 — Övervakning & incidenthantering

---

## Varför strukturerad loggning?

Joinly hade tidigare bara `console.log` — ostrukturerad text som inte kan filtreras, sökas eller larmas på. Det identifierades som ett högrisk-hot i vår STRIDE-analys:

> **R1 — Repudiation:** En angripare kan utföra skadliga handlingar (misslyckade inloggningar, obehöriga åtkomstförsök) utan att lämna spår.

Lösningen är **Pino** — ett snabbt Node.js-loggningsbibliotek som skriver strukturerad JSON. JSON-format är maskinläsbart och kan skickas till log-aggregatorer (t.ex. Loki, Elasticsearch) för automatisk analys och larm.

---

## Implementation

### Filer som ändrades

| Fil | Vad som lades till |
|-----|--------------------|
| `api/src/logger.ts` | Ny fil — central pino-instans som exporteras i hela API:et |
| `api/src/index.ts` | pino-http middleware (automatisk HTTP-loggning) + global error handler |
| `api/src/routes/auth.ts` | Explicit loggning: login success/failed, logout |
| `api/src/middleware/acl.ts` | Explicit loggning: acl_denied (401 och 403) |

### Hur logger.ts fungerar

```typescript
const logger = pino({
  level: process.env.LOG_LEVEL || "info",
  base: { service: "joinly-api" },
  transport: process.env.NODE_ENV !== "production"
    ? { target: "pino-pretty" }  // Färgad terminal i dev
    : undefined,                  // Ren JSON i produktion
})
```

**Dev-miljö:** Läsbar, färgad terminal-output via pino-pretty  
**Produktion:** Ren JSON — redo att skickas till en log-aggregator

---

## Vad loggas — och varför

### Automatisk loggning (pino-http)

Varje HTTP-request loggas automatiskt:

```json
{
  "service": "joinly-api",
  "req": { "method": "GET", "url": "/api/events", "ip": "::1" },
  "res": { "statusCode": 200 },
  "responseTime": 6
}
```

Filtreras bort (brus utan säkerhetsvärde):
- `/api/health` — körs konstant av CI/CD
- `OPTIONS` — CORS preflight från webbläsaren

### Explicit säkerhetsloggning

| Händelse | Nivå | Fält | Varför |
|----------|------|------|--------|
| Lyckad inloggning | `info` | event, userId, role, ip | Baslinje för normal aktivitet |
| Misslyckad inloggning | `warn` | event, reason, userId*, ip | Detekterar brute force |
| Utloggning | `info` | event, userId, ip | Spårbarhet |
| ACL nekad (401) | `warn` | event, reason, path, method, ip | Obehörigt åtkomstförsök |
| ACL nekad (403) | `warn` | event, reason, userId, path, method, ip | Privilege escalation-försök |
| Serverfel (500) | `error` | event, error, path, method, ip | Tekniskt fel som kräver åtgärd |

*userId loggas inte vid `user_not_found` — det finns inget ID att logga.

---

## Vad loggas ALDRIG

| Data | Anledning |
|------|-----------|
| Lösenord | Grundläggande säkerhetsprincip |
| JWT-tokens | En läckt token ger obehörig access |
| Request body | Kan innehålla personuppgifter (GDPR) |
| Cookies | Kan innehålla sessionsdata |
| E-postadresser | Personuppgift — userId räcker för spårbarhet |

Teknisk implementation: `redact: ["req.body", "req.headers.authorization", "req.headers.cookie"]` i pino-http tar bort dessa fält automatiskt från alla HTTP-loggar.

---

## Hur incidenter kan upptäckas

### Brute force mot login

**Signal:** Många `login_failed`-loggar från samma IP inom kort tid

```json
{ "event": "login_failed", "reason": "invalid_password", "ip": "192.168.1.1" }
{ "event": "login_failed", "reason": "invalid_password", "ip": "192.168.1.1" }
{ "event": "login_failed", "reason": "invalid_password", "ip": "192.168.1.1" }
```

**Befintligt skydd:** Rate limiting blockerar automatiskt efter 5 försök/15 min  
**Loggningens roll:** Bekräftar att rate limiting triggar, ger IP för eventuell manuell blockering

### Privilege escalation-försök

**Signal:** `acl_denied` med `reason: "forbidden"` på admin-endpoints från ett user-konto

```json
{ "event": "acl_denied", "reason": "forbidden", "userId": "abc-123", "path": "/api/acl", "method": "GET" }
```

**Vad det indikerar:** En inloggad användare testar systematiskt endpoints de inte har rätt till

### Onormal serveraktivitet

**Signal:** Plötslig ökning av `server_error`-loggar (500)

```json
{ "event": "server_error", "error": "SQLITE_FULL", "path": "/api/events", "method": "POST" }
```

---

## Koppling till STRIDE

| STRIDE-hot | Loghändelse som detekterar det |
|------------|-------------------------------|
| S — Spoofing (stulen JWT) | `login_success` från ovanlig IP, `acl_denied` med känd userId |
| R — Repudiation | Alla händelser ovan — nu finns spår |
| I — Info disclosure | `server_error` fångar stack traces (loggas men visas ej för klient) |
| E — Elevation of privilege | `acl_denied` reason: forbidden på admin-endpoints |

---

## Om ni vill logga i era egna routes

Importera logger och använd rätt nivå:

```typescript
import logger from "../logger.js"

// Normal händelse
logger.info({ event: "event_created", eventId, userId, ip: req.ip })

// Säkerhetsvarning
logger.warn({ event: "something_suspicious", reason: "why", userId, ip: req.ip })
```

**Miljövariabler:**
- `LOG_LEVEL` — default `"info"`. Sätt `"debug"` för verbose output.
- `NODE_ENV=production` — stänger av pino-pretty, ger ren JSON.
