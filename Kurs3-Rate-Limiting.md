# Rate limiting på write-endpoints

> PR #96 — merged
> Åtgärdar [STRIDE](https://github.com/andrey-prokhorov/joinly/wiki/Kurs3-STRIDE) D1 (Denial of Service) — identifierat i hotmodelleringen som högprioriterat hot

---

## Bakgrund: STRIDE D1

STRIDE-analysen identifierade **D1 (Denial of Service)** som ett hot med hög prioritet:

> *Rate limiting saknas på write-endpoints efter inloggning. En autentiserad användare kan utan begränsning skapa events, skicka chat-meddelanden och registrera sig för events.*

Sedan kurs 2 har Joinly rate limiting enbart på `/login` och `/register` — skydd mot brute force vid autentisering. Alla endpoints som kräver inloggning saknade skydd mot överbelastning.

En inloggad användare (eller ett skript med en stulen token) kunde:
- Skicka tusentals chat-meddelanden per sekund och fylla databasen
- Skapa hundratals events automatiskt
- Massregistrera sig för events

Konsekvens: databasen växer okontrollerat, servern (Railway free tier) degraderas för alla användare.

---

## Vad som är gjort

### Ny fil: `api/src/utils/rate-limiters.ts`

En delad hjälpfil med två exporterade funktioner:

```typescript
// Noop-middleware: används när rate limiting är avstängt (CI/test)
export const noopMiddleware = (_req, _res, next) => next()

// Skapar en rate limiter eller returnerar noop beroende på konfiguration
export const createLimiter = (max, windowMs, message) =>
  config.rateLimit.enabled
    ? rateLimit({ windowMs, max, message: { message }, standardHeaders: true, legacyHeaders: false })
    : noopMiddleware
```

Genom att centralisera detta undviks duplicerad kod och toggle-logiken finns på ett ställe.

### Uppdaterad: `api/src/routes/events.ts`

Fyra limiters tillagda och kopplade till respektive route:

| Route | Limiter | Max | Fönster |
|-------|---------|-----|---------|
| `POST /api/events` | `createEventLimiter` | 10 | 15 min |
| `PUT /api/events/:id` | `updateEventLimiter` | 20 | 15 min |
| `DELETE /api/events/:id` | `deleteEventLimiter` | 10 | 15 min |
| `POST /api/events/:id/chat` | `chatLimiter` | 60 | 1 min |

### Uppdaterad: `api/src/routes/registrations.ts`

Två limiters tillagda:

| Route | Limiter | Max | Fönster |
|-------|---------|-----|---------|
| `POST /api/events/:eventId/register` | `registerLimiter` | 20 | 15 min |
| `DELETE /api/events/:eventId/register` | `unregisterLimiter` | 20 | 15 min |

### Uppdaterad: `api/src/index.ts`

Startloggen visar nu om rate limiting är aktiverat eller avstängt — synligt i terminal, Docker-loggar och Railway:

```
Rate limiting: aktiverat
```

eller

```
Rate limiting: AVSTÄNGT (RATE_LIMIT_ENABLED=false)
```

---

## Komplett översikt — alla rate limits i systemet

### Auth-endpoints (befintliga sedan kurs 2)

| Endpoint | Max | Fönster | Nyckel |
|---|---|---|---|
| `POST /api/auth/login` | 10 | 15 min | Per IP |
| `POST /api/auth/login` | 5 | 15 min | Per e-postadress |
| `POST /api/auth/register` | 5 | 15 min | Per IP |

Login har dubbelt skydd: per IP (stoppar en angripare från ett ställe) och per e-post (stoppar distribuerade attacker mot ett specifikt konto).

### Write-endpoints (tillagda nu)

| Endpoint | Max | Fönster | Nyckel |
|---|---|---|---|
| `POST /api/events` | 10 | 15 min | Per IP |
| `PUT /api/events/:id` | 20 | 15 min | Per IP |
| `DELETE /api/events/:id` | 10 | 15 min | Per IP |
| `POST /api/events/:id/chat` | 60 | 1 min | Per IP |
| `POST /api/events/:eventId/register` | 20 | 15 min | Per IP |
| `DELETE /api/events/:eventId/register` | 20 | 15 min | Per IP |

### GET-endpoints

Inga GET-endpoints har rate limiting. Läsoperationer belastar servern minimalt och polling (chat var 5:e sekund) är ett separat hot, D2, som bedömts som låg prioritet.

---

## Varför olika gränser för olika endpoints?

Endpoints har väldigt olika förväntad användningsfrekvens.

**Chat (60/min):** Motsvarar 1 meddelande per sekund, över normal mänsklig skrivhastighet men långt under vad ett skript genererar. Legitima användare träffar aldrig denna gräns.

**Skapa/radera event (10/15 min):** Att skapa ett event är en ovanlig handling. En normal användare skapar kanske ett event i veckan. 10 på 15 minuter är generöst för legitima användare men stoppande för automatiserade angrepp.

**Uppdatera event (20/15 min):** Redigering är vanligare än skapande, därav en något högre gräns.

**Registrering/avanmälan (20/15 min):** En användare kan anmäla sig till flera events i rad. 20 på 15 minuter täcker normala användningsfall.

---

## CI-toggle: RATE_LIMIT_ENABLED

Newman-testerna körs med `RATE_LIMIT_ENABLED=false` i CI. Utan detta skulle testerna snabbt träffa limiterna och returnera 429 istället för förväntade statuskoder.

Samma toggle fanns sedan tidigare för auth-endpoints. Denna implementation återanvänder exakt samma mekanism — konsekvent beteende genom hela systemet.

---

## Reflektion: per IP vs per inloggad användare

För autentiserade endpoints vore det konceptuellt bättre att räkna per **användar-ID** (från JWT) istället för per IP-adress. En angripare med flera IP-adresser kan kringgå en per-IP-limit.

Det är tekniskt möjligt med `keyGenerator` i express-rate-limit:

```typescript
keyGenerator: (req) => (req as AuthRequest).user?.id ?? req.ip ?? "unknown"
```

Middleware-kedjan kör `optionalAuth` före route-handlers, så `req.user` finns tillgängligt.

**Varför per-IP valdes ändå:**
- Per-IP är branschstandard och enklast att resonera kring
- Rate limitern är in-memory och delas inte mellan server-instanser. Skalning till flera instanser kräver Redis oavsett om nyckeln är IP eller user-ID
- Risken för sofistikerade distribuerade attacker mot Joinly bedöms som låg

För ett produktionssystem med känslig data eller betalningar hade per-user-ID varit rätt val. Detta noteras som teknisk skuld.

---

## Reflektion: känd begränsning vid delad NAT

Rate limitern räknar per IP-adress. Om flera användare delar samma utgående IP (företagsnätverk, delat WiFi) summeras deras requests i samma räknare.

Exempel: med chatgränsen 60/min och 5 aktiva användare på samma nätverk är det 12 meddelanden per person per minut, relativt snålt.

För Joinlys målgrupp (privatpersoner från hemmanätverk eller mobildata) bedöms detta inte som ett reellt problem. Det är en känd begränsning av designvalet.

---

## Reflektion: frontend hanterar inte 429

Backend returnerar korrekt HTTP 429 med felmeddelande vid överbelastning. Frontend (`EventChat.tsx`) hanterar dock inte detta svar — meddelandet läggs till optimistiskt i chatten men 429-svaret ignoreras tyst.

För fullständig produktionskvalitet borde frontend:
- Fånga 429-svar och visa ett användarvänligt meddelande
- Ta bort det optimistiskt tillagda meddelandet vid misslyckad sändning
- Tillfälligt inaktivera skicka-knappen

Denna ändring prioriterades ned inför demo (2026-04-29) för att undvika risk för regressioner i frontend. Noteras som teknisk skuld.

---

## Testat och verifierat

Newman-testsviten kördes efter implementationen med `RATE_LIMIT_ENABLED=false`:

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

## Viktiga implementationsnoteringar

### trust proxy — nödvändigt vid reverse proxy

`app.set("trust proxy", 1)` måste sättas på Express-appen när API:et körs bakom en reverse proxy (Railway, nginx, Caddy m.fl.).

**Utan detta:** Express ser proxy-serverns IP-adress (t.ex. `10.0.0.1`) som klient-IP i `req.ip`. Alla användare på Railway delar då samma IP och därmed samma rate limit-bucket — en enda aktiv användare kan oavsiktligt trigga 429 för alla andra.

**Med `trust proxy`:** Express läser `X-Forwarded-For`-headern som proxyn sätter, och `req.ip` innehåller klientens riktiga IP-adress.

Värdet `1` innebär att vi litar på en nivå av proxy, vilket stämmer med Railways arkitektur.

### Viktigt: antal proxy-hopp måste stämma

Värdet i `trust proxy` måste matcha **exakt hur många proxy-lager** som finns framför Express. Lägger man till ett lager emellan — t.ex. Cloudflare, en CDN, eller en lastbalanserare — ökar antalet hopp och värdet måste justeras:

| Setup | Hopp | Värde |
|-------|------|-------|
| Railway / Vercel / AWS App Runner (standard) | 1 | `trust proxy: 1` |
| nginx → Express (self-hosted) | 1 | `trust proxy: 1` |
| AWS CloudFront + ALB → Express | 2 | `trust proxy: 2` |
| Cloudflare + nginx → Express | 2 | `trust proxy: 2` |

**Varför det spelar roll:** Om värdet är för lågt läses inte `X-Forwarded-For` korrekt och `req.ip` blir proxyn IP — rate limiting slår inte mot rätt klient. Om värdet är för högt kan en angripare fabricera `X-Forwarded-For`-headern och fejka sin IP-adress för att kringgå rate limiting.

Tumregel: räkna proxylager, sätt exakt rätt värde, och revidera om infrastrukturen förändras.

### Gemensam helper — en källa till sanning

`auth.ts` hade tidigare en egen lokal `noopMiddleware` och `createRateLimiter`. Nu importerar alla routes från `utils/rate-limiters.ts`. Fördelen är att om vi t.ex. ändrar standardvärden för `standardHeaders` eller lägger till `keyGenerator` gör vi det på ett ställe och det gäller hela systemet.

### Produktionsskydd — varning vs hård stopp

Kommentaren i `rate-limiters.ts` säger att rate limiting i produktion *alltid* ska vara aktiverat. En möjlig förstärkning är att kasta ett fel vid start om `config.isProduction() && !config.rateLimit.enabled` — istället för att bara logga en varning.

Vi valde att behålla varningen av pragmatiska skäl: det kan finnas situationer (t.ex. debugging i produktion) där man tillfälligt behöver stänga av det utan att bygga om. För ett system med betalningar eller känsliga data hade ett hårt stopp varit rätt val. Noteras som teknisk skuld.

---

## Koppling till kurskrav

Från checklistan:
- [x] **Rate limiting på write-endpoints** ← klar
- [x] **STRIDE D1 åtgärdad** ← klar
- [x] **Toggle för CI/testmiljö** ← klar (RATE_LIMIT_ENABLED=false)
