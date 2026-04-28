# Säkerhet i projektet

Beskrivning av grundläggande skydd av data, identitet och åtkomst i Joinly.

_Senast uppdaterad: 2026-04-28_

---

## Backend

### Autentisering (JWT)

- Alla skyddade endpoints kräver `Authorization: Bearer <token>` i headern
- Tokens signeras med en hemlig nyckel (`JWT_SECRET`) som **måste** bytas från default i produktion - servern vägrar starta annars
- Token har begränsad livslängd (default 24h, konfigureras via miljövariabel `JWT_EXPIRES_IN`)

### Token Blacklist (Logout)

JWT-tokens är stateless - servern kan normalt inte invalidera dem. För att möjliggöra riktig utloggning använder vi en **token blacklist**:

1. Vid logout sparas token i `token_blacklist`-tabellen med utgångstid
2. Auth-middleware kontrollerar blacklist **innan** JWT verifieras
3. Utgångna tokens rensas automatiskt vid serverstart

### Timing Attack Prevention

Login-endpointen kör alltid `bcrypt.compare()`, även om användaren inte finns i databasen. Detta förhindrar att en angripare kan mäta svarstiden för att avgöra om en e-postadress är registrerad.

### Rate Limiting

Auth-endpoints och write-endpoints skyddas mot brute-force och missbruk:

| Endpoint | Gräns per IP | Gräns per email | Fönster |
|----------|-------------|-----------------|---------|
| `/api/auth/register` | 5 req | - | 15 min |
| `/api/auth/login` | 10 req | 5 req | 15 min |
| `POST /api/events` | 10 req | - | 15 min |
| `PUT /api/events/:id` | 20 req | - | 15 min |
| `DELETE /api/events/:id` | 10 req | - | 15 min |
| `POST /api/events/:id/chat` | 30 req | - | 15 min |
| Event-registrering/avanmälan | 10 req | - | 15 min |

Login har dubbel rate limiting (IP + email) för att skydda mot distribuerade attacker.

Maximal lösenordslängd (128 tecken) förhindrar DoS via extremt långa lösenord som belastar bcrypt-hashning.

### Request Body Size Limit

`express.json({ limit: "10kb" })` begränsar storleken på inkommande JSON-payloads. Det skyddar mot DoS-attacker där en angripare skickar enorma request-bodies för att tömma serverns minne. Alla legitima anrop i Joinly är långt under 1 kB.

### ACL - Rollbaserad åtkomstkontroll

Behörigheter styrs via en `acl`-tabell i databasen med 24 regler. Varje request matchas mot dessa regler.

**Flöde vid varje request:**

1. JWT extraheras (om den finns) - sätter `req.user`
2. ACL-middleware matchar metod + route + roll mot reglerna
3. Om `fieldMatchingUserId` finns i regeln - verifiera att användaren äger resursen
4. Ingen matchande regel = **403 Forbidden** (secure by default)

**Roller:**

| Roll | Betydelse | Exempel |
|------|-----------|---------|
| `*` | Alla, även ej inloggade | register, login, health |
| `user,admin` | Kräver inloggning | events, registreringar, chat |
| `user` + ägarskapskontroll | Bara ägaren | redigera/ta bort egna events |
| `admin` | Bara admin | redigera/ta bort alla events, hantera ACL |

### SQL Injection-skydd

API:et skyddas med **defense in depth** - tre oberoende lager:

**Lager 1: Input-validering** - Validators blockerar SQL-tecken i känsliga fält (email) och validerar format/längd.

**Lager 2: Prepared statements** - Alla databasfrågor använder parameteriserade queries via better-sqlite3. Användarinput tolkas aldrig som SQL-kod.

```typescript
// Prepared statement - SQL och data hanteras separat
db.prepare("SELECT * FROM users WHERE email = ?").get(email)
```

**Lager 3: UUID-validering och route-whitelist** - ID-parametrar valideras som UUID-format. ACL-middleware matchar bara definierade routes.

**Testverifiering:** 11 automatiserade Newman-tester verifierar SQL injection-skyddet mot login, filter, register, event-skapande och ID-parametrar. Alla attacker blockeras och databasen förblir intakt.

### Hantering av hemligheter

- Alla secrets (JWT_SECRET, seed-lösenord) lagras som miljövariabler i `.env` lokalt och i **GitHub Secrets** i CI
- `.env`-filer är gitignored och committas aldrig
- `.env.example` finns som mall utan riktiga värden

### Rate limiting i CI

Rate limiting är avstängd i CI (`RATE_LIMIT_ENABLED=false`) eftersom Newman-testerna kör över 100 requests inom kort tid och annars skulle blockeras. I produktion ska rate limiting alltid vara aktiverad.

### Produktionskrav

| Krav | Varför |
|------|--------|
| `JWT_SECRET` bytt från default | Servern vägrar starta med default-värdet |
| `ACL_ENABLED=true` | Utan ACL kan alla nå alla endpoints |
| `RATE_LIMIT_ENABLED=true` | Utan rate limiting är brute-force möjlig |
| `NODE_ENV=production` | Styr seed-data, felmeddelanden m.m. |

---

## Frontend

- Global 401-hantering: automatisk redirect till login vid utgången eller ogiltig token (`api.ts`)
- 403-hantering: komponenter visar felmeddelande vid nekad åtkomst
- Route-skydd: `/events` och `/my-events` kräver inloggning via `beforeLoad`-check, annars redirect till `/login`
- JWT-token sparas i localStorage och skickas automatiskt i `Authorization`-headern
- End-to-end-tester (Playwright) körs vid varje PR - 3 testfiler (startsida, eventlista, eventdetaljer)
- `npm audit` körs vid varje PR (blockerar vid HIGH/CRITICAL)

### Content Security Policy (nginx)

Frontend-appen serveras av nginx och skickar en `Content-Security-Policy`-header med varje svar:

```
default-src 'self'
script-src 'self'                          ← blockerar XSS-scriptinjektion
style-src 'self' 'unsafe-inline'           ← krävs för MUI/Emotion runtime styles
img-src 'self' data:
connect-src 'self' https://api-production-4072.up.railway.app
font-src 'self' data:
object-src 'none'                          ← blockerar Flash och plugins
base-uri 'self'
```

`script-src 'self'` är det viktigaste direktivet — det blockerar exekvering av injicerade scripts (XSS). `style-src 'unsafe-inline'` krävs för att MUI:s CSS-in-JS (Emotion) injicerar `<style>`-taggar i DOM vid runtime.

---

## Fysisk säkerhet

- Bara registrerade och inloggade användare ser events och deltagare
- Motivering: vi vill inte att okända personer dyker upp på fysiska träffar

---

## CI/CD-pipeline (säkerhetsrelaterat)

- `npm audit` körs automatiskt vid varje PR - blockerar merge vid HIGH/CRITICAL sårbarheter
- Lint (Biome) körs vid varje API-PR (backend)
- Newman API-tester (inkl. SQL injection och ACL-tester) körs vid varje PR
- Branch protection på main - kräver godkänd PR-review

---

## Testning (säkerhetsrelaterat)

| Testtyp | Antal | Vad testas |
|---------|-------|------------|
| SQL injection (Newman) | 11 tester, 40 assertions | Alla attackvektorer mot alla input-fält |
| ACL-säkerhet (Newman) | 4 tester, 12 assertions | Rollbaserad åtkomst + ägarskapskontroll |
| Auth-flöde (Newman) | Ingår i övriga samlingar | Login, register, logout, token-hantering |
| Totalt Newman | 104 requests, 208 assertions | 8 testsamlingar |

---

## Säkerhetsaudit och kända avgränsningar

Vi genomförde en säkerhetsaudit av API:et (2026-03-04) där vi testade fem attackvektorer: JWT-förfalskning, ID-manipulation, ID-injection, brute-force av UUID och obehörig chattåtkomst. **Alla fem blockerades.**

Det finns dock saker vi medvetet valt att inte åtgärda inom projektets ramar:

| Avgränsning | Kommentar |
|-------------|-----------|
| Ingen DB-lookup per request efter JWT-verifiering | Bara `/auth/me` verifierar att användaren fortfarande finns. Acceptabelt eftersom det inte finns någon delete-user-endpoint, tokens har 24h expiry (alt vad som sätts i env) och blacklistas vid logout |
| Ingen token rotation | I produktion hade vi implementerat refresh tokens och kortare expiry |
| E-postadresser synliga för andra inloggade användare | Praktiskt under utveckling men i produktion hade vi visat enbart namn och dolt e-post bakom profilinställningar |
| Seed-data med fiktivt creator_user_id | Dataintegritetsproblem i testdata, inte en säkerhetsbrist |

Dessa är medvetna prioriteringar då vi har avgränsat utifrån att detta är en skoluppgift med begränsad tid. Att identifiera och dokumentera kända brister är i sig en del av ett DevSecOps-arbetssätt.

---

## Detaljerad dokumentation

Se `api/docs/security.md` i repot för fullständig teknisk dokumentation med alla 24 ACL-regler, kodexempel och testresultat.
