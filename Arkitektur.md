# Arkitektur

## Översikt

Joinly är uppdelat som en monorepo med två huvuddelar:

- **api/** - Backend REST API (Node.js / Express 5 / TypeScript)
- **app/** - Frontend SPA (React 19 / Vite / TypeScript)

Frontend och backend körs som separata processer. Frontend anropar backend via REST-anrop med JWT-token i Authorization-headern.

<img width="721" height="307" alt="joinly_v3 drawio" src="https://github.com/user-attachments/assets/31da0265-4550-43a1-8dc5-4c380e640590" />

---

## Backend-arkitektur

### Projektstruktur

```
api/src/
├── index.ts                  # Server setup, middleware-kedja, routes
├── config.ts                 # Miljövariabler och inställningar
├── db/
│   ├── database.ts           # SQLite-anslutning, schema, seed
│   ├── database-users.ts     # Users-operationer
│   ├── database-events.ts    # Events-operationer
│   ├── database-registrations.ts  # Eventanmälningar
│   ├── database-chat.ts      # Chattmeddelanden
│   ├── database-acl.ts       # ACL-regler (24 st)
│   └── database-blacklist.ts # Token blacklist för logout
├── middleware/
│   ├── auth.ts               # JWT-verifiering, sätter req.user
│   └── acl.ts                # Rollbaserad åtkomstkontroll
├── routes/
│   ├── auth.ts               # Register, login, logout, me
│   ├── events.ts             # CRUD för events + chat
│   ├── registrations.ts      # Anmälan/avanmälan
│   └── myevents.ts           # Mina events (anmälda + skapade)
└── utils/
    └── validators.ts         # Input-validering (email, lösenord, UUID)
```

### Middleware-kedja

Varje request passerar genom dessa lager i ordning:

```
Request
  → CORS (tillåter frontend-origin)
  → Helmet (security headers)
  → Rate Limiting (brute-force-skydd på auth-endpoints)
  → JSON Parser (tolkar request body)
  → Request Logger (loggar metod + URL)
  → Auth Middleware (extraherar JWT → req.user)
  → ACL Middleware (kontrollerar behörighet mot 24 regler)
  → Route Handler (affärslogik)
```

Auth- och ACL-middleware körs på alla `/api/`-routes. Auth extraherar användarinfo om token finns, ACL avgör om requesten tillåts baserat på roll och ägarskapskontroll.

### Databasdesign

SQLite via better-sqlite3 (synkront, snabbt, en fil). Databasen skapas och seedas automatiskt vid serverstart i development.

**Tabeller och relationer:**

```
users
  ├── id (UUID, PK)
  ├── email (unique)
  ├── password_hash (bcrypt)
  ├── name, role
  └── registered_at

events
  ├── id (UUID, PK)
  ├── creator_user_id (FK → users)
  ├── title, description
  ├── city, category
  └── start_date, end_date

event_registrations
  ├── id (UUID, PK)
  ├── event_id (FK → events)
  ├── user_id (FK → users)
  └── registered_at

chat_messages
  ├── id (UUID, PK)
  ├── event_id (FK → events)
  ├── user_id (FK → users)
  ├── message
  └── created_at

acl
  ├── id (integer, PK)
  ├── method, route
  ├── roles (*, user, admin)
  └── fieldMatchingUserId (ägarskapskontroll)

token_blacklist
  ├── token (PK)
  └── expires_at
```

Foreign keys är aktiverade. Varje tabell har sin egen databasmodul (`database-*.ts`) med funktioner för CRUD-operationer.

### REST API och autentisering

API:et har 17 endpoints som följer REST-konventioner: auth (register, login, logout, me), events (CRUD + filtrering), eventanmälan, chat och hälsokontroll.

Autentisering sker via JWT-tokens. Användaren loggar in, får en token, och skickar den i `Authorization`-headern vid varje request. Auth-middleware extraherar användarinfo, ACL-middleware kontrollerar behörighet. Vid logout blacklistas token i databasen.

> Detaljerad API-dokumentation med alla endpoints, request/response-exempel och JWT-flöde finns i `api/docs/`:
> - [api/docs/api-guide.md](../blob/main/api/docs/api-guide.md) - Endpoints och JWT-flöde
> - [api/docs/database.md](../blob/main/api/docs/database.md) - Databasschema och relationer
> - [api/docs/security.md](../blob/main/api/docs/security.md) - ACL-regler, rate limiting, säkerhet

---

## Frontend-arkitektur

### Projektstruktur

```
app/src/
├── routes/
│   ├── __root.tsx            # Layout med navigation
│   ├── index.tsx             # Redirect till /start
│   ├── start.tsx             # Startsida
│   ├── login.tsx             # Inloggning
│   ├── register.tsx          # Registrering
│   ├── events.tsx            # Eventlista
│   ├── events-detail.$eventId.tsx  # Eventdetalj + chat
│   └── my-events.tsx         # Mina events
└── ...
```

- **TanStack Router** med filbaserad routing - varje fil i `routes/` blir en route
- **Material UI (MUI)** för komponenter och layout
- **Route-skydd:** `/events` och `/my-events` kräver inloggning via `beforeLoad`-check
- **Global felhantering:** 401 → redirect till login, 403 → felmeddelande

---

## Designbeslut

| Beslut | Motivering |
|--------|------------|
| SQLite istället för PostgreSQL | Enkel setup, ingen extern server behövs, bra för prototyp |
| Monorepo (api/ + app/) | Allt på ett ställe, enklare CI och gemensam versionshantering |
| JWT istället för sessions | Stateless, skalbart, standard för REST API:er |
| Databasdriven ACL | Flexibelt - regler kan ändras utan kodändringar, 24 regler seedas |
| UUID för alla ID:n | Förhindrar att användare gissar andras ID:n (enumeration attacks) |
| Express 5 | Inbyggt stöd för async route handlers, modernare felhantering |
| Biome istället för ESLint | Snabbare, enklare config, hanterar både lint och format |
| Alla endpoints kräver inloggning | Fysisk säkerhet - okända ska inte se events/deltagare |

Vi har även identifierat och dokumenterat kända avgränsningar - saker vi medvetet valt att inte implementera inom projektets tidsram men som hade behövts i produktion (t.ex. token rotation och DB-lookup per request). Se [Säkerhet i projektet](Säkerhet-i-projektet#säkerhetsaudit-och-kända-avgränsningar) för detaljer.
