# Arkitektur — Kurs 3 (Slutprojekt)

> Skapad: 2026-04-16
> Uppdaterad: 2026-04-28 — åtgärder efter STRIDE-analys noterade
> Underlag för hotmodellering (STRIDE), containerisering och deployment

---

## Översikt

Joinly består av tre komponenter: frontend i webbläsaren, backend/API på server och en SQLite-databas på samma server som backend.

```mermaid
graph TD
    USER["Användare"]
    FE["Frontend — React + Vite"]
    TRUST(["Trust boundary: HTTPS"])
    API["Backend — Express + Node.js"]
    DB["Databas — SQLite"]

    USER -->|"använder appen"| FE
    FE -->|"HTTP-anrop + JWT"| TRUST
    TRUST -->|"validerad request"| API
    API -->|"läser / skriver"| DB
```

---

## Komponenter

| Komponent | Teknologi | Var den körs |
|-----------|-----------|--------------|
| Frontend | React 19 + Vite + TypeScript | Webbläsaren (statiska filer), serveras av nginx i Docker-container på Railway |
| Backend/API | Express 5 + Node.js 22 + TypeScript | Docker-container på Railway (multi-stage build, non-root) |
| Databas | SQLite via better-sqlite3 | Samma container som backend, persistent via Railway Volume |

> Containerisering och deployment dokumenteras i detalj på [Kurs3-Deploy](Kurs3-Deploy).

---

## Dataflöden

1. **Inloggning** — Användaren skriver email/lösenord → frontend skickar till `/api/auth/login` → backend svarar med JWT-token
2. **Autentiserade anrop** — Frontend sparar token i localStorage och skickar den som `Authorization: Bearer <token>` vid varje anrop
3. **Åtkomstkontroll** — Backend validerar token (auth-middleware) och kollar behörighet mot ACL-regler (acl-middleware) innan data returneras
4. **Databasanrop** — Backend läser och skriver till SQLite med parameteriserade queries (prepared statements)

---

## Trust boundaries

| Gräns | Skydd | Risk / Status |
|-------|-------|------|
| Webbläsare → Server | JWT Bearer-token, HTTPS i prod, CORS-whitelist | HTTP i dev (okrypterat), token lagras i localStorage |
| Frontend-route → Skyddad sida | `hasToken()`-kontroll i router | Klientsidigt skydd — kringgångbart, backend är det verkliga skyddet |
| Backend → Databas | Parameteriserade queries, whitelist på tabell/fält | Lokal filbaserad DB, inga nätverksgränser |
| Publik → API | ACL "secure by default" (nekar om ingen regel matchar) | ~~Swagger exponerar hela API-strukturen publikt~~ — **åtgärdat**: Swagger är avstängt i produktion via `SWAGGER_ENABLED=false`. Se [Kurs3-STRIDE](Kurs3-STRIDE) I1. |

---

## Middleware-kedja (backend)

Varje request passerar dessa lager i ordning:

```
Request
  → Helmet        (security headers)
  → CORS          (tillåter frontend-origin)
  → Pino HTTP     (loggar alla requests strukturerat) ← tillagt efter STRIDE R1
  → JSON parser   (tolkar request body, max 10 kb)   ← begränsad efter STRIDE D
  → Rate limiter  (per endpoint och IP)               ← utökat efter STRIDE D1, se Kurs3-Rate-Limiting
  → Auth          (extraherar JWT → req.user, om token finns)
  → ACL           (kontrollerar behörighet mot 24 regler i databasen)
  → Route handler
```

> Loggning dokumenteras i [Kurs3-Loggning](Kurs3-Loggning). Rate limiting i [Kurs3-Rate-Limiting](Kurs3-Rate-Limiting). Säkerhetsåtgärder kopplade till STRIDE i [Kurs3-STRIDE](Kurs3-STRIDE).

