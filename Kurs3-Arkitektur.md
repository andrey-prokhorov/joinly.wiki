# Arkitektur — Kurs 3 (Slutprojekt)

> Skapad: 2026-04-16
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
| Frontend | React 19 + Vite + TypeScript | Webbläsaren (statiska filer) |
| Backend/API | Express 5 + Node.js 22 + TypeScript | Server (Railway i prod) |
| Databas | SQLite via better-sqlite3 | Samma server som backend (fil på disk) |

---

## Dataflöden

1. **Inloggning** — Användaren skriver email/lösenord → frontend skickar till `/api/auth/login` → backend svarar med JWT-token
2. **Autentiserade anrop** — Frontend sparar token i localStorage och skickar den som `Authorization: Bearer <token>` vid varje anrop
3. **Åtkomstkontroll** — Backend validerar token (auth-middleware) och kollar behörighet mot ACL-regler (acl-middleware) innan data returneras
4. **Databasanrop** — Backend läser och skriver till SQLite med parameteriserade queries (prepared statements)

---

## Trust boundaries

| Gräns | Skydd | Risk |
|-------|-------|------|
| Webbläsare → Server | JWT Bearer-token, HTTPS i prod, CORS-whitelist | HTTP i dev (okrypterat), token lagras i localStorage |
| Frontend-route → Skyddad sida | `hasToken()`-kontroll i router | Klientsidigt skydd — kringgångbart, backend är det verkliga skyddet |
| Backend → Databas | Parameteriserade queries, whitelist på tabell/fält | Lokal filbaserad DB, inga nätverksgränser |
| Publik → API | ACL "secure by default" (nekar om ingen regel matchar) | Swagger exponerar hela API-strukturen publikt |

---

## Middleware-kedja (backend)

Varje request passerar dessa lager i ordning:

```
Request
  → Helmet      (security headers)
  → CORS        (tillåter frontend-origin)
  → JSON parser (tolkar request body)
  → Auth        (extraherar JWT → req.user, om token finns)
  → ACL         (kontrollerar behörighet mot 24 regler i databasen)
  → Route handler
```

