# STRIDE-analys: Joinly

> Genomförd: 2026-04-16  
> Baserad på granskning av faktisk källkod i `api/src/` och `app/src/`  
> Uppdaterad: 2026-04-27 (R1 åtgärdad, I1 åtgärdad + förstärkt med dynamisk import, T4 tillagd, S3/I5/R3 tillagda från Andreys analys)

---

## Vad är STRIDE?

STRIDE är ett ramverk för att systematiskt identifiera säkerhetshot. Varje bokstav representerar en hotkategori. OWASP Top 10 användes som bakgrundsreferens parallellt med analysen.

| Bokstav | Kategori | Frågan vi ställer |
|---------|----------|-------------------|
| **S** | Spoofing | Kan någon utge sig för att vara någon annan? |
| **T** | Tampering | Kan någon manipulera data? |
| **R** | Repudiation | Kan någon förneka att de gjorde något? |
| **I** | Information Disclosure | Kan känslig information läcka? |
| **D** | Denial of Service | Kan tjänsten göras otillgänglig? |
| **E** | Elevation of Privilege | Kan någon få mer behörighet än de ska ha? |

---

## Fullständig STRIDE-tabell

Analysen täcker hela systemet: frontend, backend/API, databas och CI/CD-pipeline. 19 hot identifierades totalt.

| # | Kategori | Hot | Sannolikhet | Konsekvens | Prioritet |
|---|----------|-----|-------------|------------|-----------|
| S1 | Spoofing | JWT-token förfalskas om `JWT_SECRET` är svag | Låg | Kritisk | 🟡 Medium |
| S2 | Spoofing | Stulna tokens återanvänds (2h giltighetstid i prod) | Medium | Hög | 🟡 Medium |
| S3 | Spoofing | Falska registreringar med annans e-postadress | Medium | Låg | 🟢 Låg |
| **T1** | **Tampering** | **JWT-token stulen via XSS, lagrad i localStorage** | **Hög** | **Kritisk** | 🔴 Hög |
| T2 | Tampering | SQL-injektion via input-fält eller query-parametrar | Låg | Hög | 🟢 Låg |
| T3 | Tampering / DoS | Obegränsad request body, enorma payloads möjliga | Hög | Medium | 🟡 Medium |
| T4 | Tampering | Komprometterad npm-dependency eller Docker base image | Medium | Hög | 🟡 Medium |
| **R1** | **Repudiation** | **Ingen persistent loggning, händelser kan inte spåras** | **Hög** | **Hög** | 🔴 Hög |
| R2 | Repudiation | Klientsidiga fel loggas till console, sparas inte | Medium | Låg | 🟢 Låg |
| R3 | Repudiation | Event-skapare kan förneka att ha ändrat ett event (inga ändringsloggar) | Låg | Låg | 🟢 Låg |
| **I1** | **Information Disclosure** | **Swagger publikt exponerat, hela API-strukturen synlig** | **Hög** | **Medium** | 🔴 Hög |
| I2 | Information Disclosure | Deltagarnas e-postadresser visas i UI | Medium | Medium | 🟡 Medium |
| I3 | Information Disclosure | Health-endpoint avslöjar `NODE_ENV` | Hög | Låg | 🟢 Låg |
| I4 | Information Disclosure | API-felmeddelanden visas direkt i frontend | Medium | Låg | 🟢 Låg |
| I5 | Information Disclosure | SQLite-filen åtkomlig direkt på filsystemet vid komprometterad server | Låg | Kritisk | 🟡 Medium |
| **D1** | **Denial of Service** | **Rate limiting saknas på write-endpoints** | **Hög** | **Medium** | 🔴 Hög |
| D2 | Denial of Service | Chat-polling var 5:e sekund per inloggad användare | Medium | Låg | 🟢 Låg |
| E1 | Elevation of Privilege | Frontend route-skydd kringgås (klientsidigt JS) | Medium | Låg | 🟢 Låg |
| E2 | Elevation of Privilege | PUT/DELETE på annans event via ID-manipulation | Låg | Hög | 🟢 Låg |

De fyra hoten markerade med 🔴 bedömdes ha tillräckligt hög kombination av sannolikhet och konsekvens för att prioriteras för åtgärd. S3 (falska registreringar) har lägre prioritet men togs med eftersom det kräver ett aktivt riskval och en operationell kontroll. Övriga hot är antingen redan kontrollerade eller accepterade på grund av låg sannolikhet eller begränsad konsekvens.

| # | Hot | Åtgärd | Status |
|---|-----|--------|--------|
| R1 | Ingen persistent loggning | Pino med strukturerad JSON-loggning | ✅ Åtgärdat [(PR #93)](https://github.com/andrey-prokhorov/joinly/pull/93) |
| T1 | JWT lagrad i localStorage, stöldrisk via XSS | Dokumenterat riskval med motivering | 📝 Hanterat |
| I1 | Swagger publikt exponerat | `SWAGGER_ENABLED`-flagga dolt per default + dynamisk import blockerar modulen i produktion | ✅ Åtgärdat [(PR #94)](https://github.com/andrey-prokhorov/joinly/pull/94) |
| D1 | Rate limiting saknas på write-endpoints | express-rate-limit på events/chat/registrations | ✅ Åtgärdat [(PR #96)](https://github.com/andrey-prokhorov/joinly/pull/96) |
| S3 | Falska registreringar, ingen e-postverifiering | Dokumenterat riskval + `REGISTRATION_ENABLED`-flagga som operationell kontroll | 📝 Hanterat |

---

## Detaljer: de 5 utvalda hoten

### R1: Ingen persistent loggning

**Drabbad komponent:** Hela backend

**Problemet:** All loggning skedde med `console.log`. När servern startades om (t.ex. vid deploy) raderades all historik. Det var omöjligt att svara på grundläggande frågor vid en incident: *Vem loggade in? När? Varifrån? Vilka endpoints anropades?*

**Åtgärd:** Installerade **Pino** med strukturerad JSON-loggning (PR #93). Vad som nu loggas:

| Händelse | Nivå | Fält |
|----------|------|------|
| Lyckad inloggning | `info` | event, userId, role, ip |
| Misslyckad inloggning | `warn` | event, reason, userId (om känd), ip |
| ACL-avslag 401/403 | `warn` | event, reason, userId (om känd), path, ip |
| Alla HTTP-requests | `info` | method, url, ip, statusCode, responseTime |
| Serverfel (5xx) | `error` | event, felmeddelande, stack trace, path, ip |

Loggas aldrig: lösenord, JWT-tokens, request body, cookies, e-postadresser.

**Koppling till STRIDE:** Löser R1. Loggarna gör det möjligt att i efterhand detektera mönster kopplade till S2 (tokenstöld), T1 (XSS-försök) och D1 (floodning av endpoints).

**Extern streaming:** Pino skriver all output till stdout enligt 12-factor-principen. Det innebär att loggarna kan kopplas till ett externt verktyg utan att ändra en rad applikationskod. Alternativ sträcker sig från ett lättviktigt skript som konsumerar Pino-strömmen och skickar notiser, till en fullständig [Loki](https://github.com/grafana/loki)/Grafana-stack med LogQL-baserade larmregler. Arkitekturen är genomtänkt och redo. Se [Kurs3-Loggning](https://github.com/andrey-prokhorov/joinly/wiki/Kurs3-Loggning) för detaljer om hur en sådan setup skulle se ut.

---

### T1: JWT lagrad i localStorage

**Drabbad komponent:** Frontend (`src/api.ts`)

**Problemet:** Autentiseringstokenen lagras i `localStorage`. All JavaScript som körs på sidan kan läsa den, inklusive skript från eventuella XSS-sårbarheter eller komprometterade tredjepartspaket. Om en angripare lyckas injicera JS på sidan är token-stöld trivialt.

**Varför vi inte åtgärdar det i kod:** Rätt lösning är `httpOnly`-cookie, vilket kräver koordinerade ändringar i både frontend och backend. Det prioriterades ned till förmån för containerisering och deployment.

**Mildrande kontroller som redan finns:**
- Helmet aktiverat med standard-CSP (`default-src 'self'`), blockerar inladdning av externa skript
- Inga `dangerouslySetInnerHTML` i koden, minskar XSS-ytan
- Token-blacklist vid logout, komprometterade tokens kan ogiltigförklaras
- JWT-livstid satt till 2h i produktion (`JWT_EXPIRES_IN=2h`), begränsar skadeonverkan vid tokenstöld

**Ytterligare åtgärd under diskussion:** Automatisk utloggning vid inaktivitet (liknande mönster används inom bank och e-legitimation). Implementeras i frontend: en timer nollställs vid varje användarinteraktion och triggar logout om ingen aktivitet skett under x minuter. Det minskar exponeringsfönstret avsevärt om en token komprometteras.

**Hantering:** Dokumenterat medvetet riskval. Skillnaden mot en ignorerad sårbarhet är att vi identifierar hotet, väger alternativet och motiverar beslutet. Det är precis vad begreppet *risk acceptance* innebär i säkerhetsarbete.

---

### I1: Swagger publikt exponerat

**Drabbad komponent:** Backend (`index.ts`)

**Problemet:** `/swagger` var tillgänglig utan inloggning och visade hela API-strukturen: alla routes, HTTP-metoder, request/response-scheman och admin-endpoints (`/api/acl`). En angripare kan kartlägga hela attackytan på sekunder utan att ens ha ett konto.

**Åtgärd (PR #94):** Swagger styrs nu av miljövariabeln `SWAGGER_ENABLED`. Om variabeln inte sätts (t.ex. i en produktionsmiljö utan `.env`-fil) är Swagger automatiskt dolt.

```
SWAGGER_ENABLED=true   → Swagger tillgänglig (lokal dev, staging)
SWAGGER_ENABLED=false  → Swagger dolt
(ej satt)              → Swagger dolt (säkert default)
```

Designprincip: explicit opt-in är säkrare än opt-out. Man måste aktivt sätta flaggan för att exponera Swagger och kan inte glömma bort att stänga av det.

**Förstärkt skydd via dynamisk import:** Under arbetet med containerisering (kurs 3) upptäcktes att `swagger-jsdoc` låg i `devDependencies` men importerades på modulnivå i `swagger.js`. Det kraschade containern efter `npm prune --production` eftersom paketet saknas i produktionsimagen. Lösningen var en dynamisk import inuti `if (config.swagger.enabled)`:

```typescript
if (config.swagger.enabled) {
  const swagger = await import("./swagger.js");
  // ...
}
```

Det innebär att importen aldrig körs i produktion och `swagger-jsdoc` aldrig laddas. PR #94 stängde av Swagger via config; den dynamiska importen stänger av den på modulnivå. Två oberoende kontroller för samma hot.

---

### D1: Rate limiting saknas på write-endpoints

**Drabbad komponent:** Backend

**Problemet:** Rate limiting finns bara på `/login` och `/register`. En autentiserad användare kan utan begränsning skapa events, skicka chat-meddelanden och registrera sig för events. En skadlig inloggad användare kan automatisera requests och fylla databasen, belasta servern och degradera tjänsten för alla.

**Åtgärd (PR #96):** Rate limiting tillagt på alla write-endpoints med individuella gränser anpassade efter förväntad användningsfrekvens. Se [Kurs3-Rate-Limiting](https://github.com/andrey-prokhorov/joinly/wiki/Kurs3-Rate-Limiting) för detaljer.

**Status:** ✅ Åtgärdat

---

### S3: Falska registreringar, ingen e-postverifiering

**Drabbad komponent:** Backend (`/api/auth/register`)

**Problemet:** Vem som helst kan skapa ett konto på den publika URL:en utan att behöva bekräfta att e-postadressen faktiskt tillhör dem. Det innebär två saker: dels kan någon registrera sig med en annans e-postadress, dels kan en angripare fylla systemet med falska konton. Utan e-postverifiering finns det inget sätt att skilja på verkliga användare och automatiserade registreringar.

**Varför vi inte implementerade e-postverifiering:** En korrekt lösning kräver en transaktionell e-posttjänst (Resend, SendGrid eller liknande) med API-nyckel, konfiguration och ett eget flöde: generera en token, sätt en utgångstid, skicka mailet, hantera retry om mailet aldrig öppnas, och hantera edge-cases som utgångna eller redan använda tokens. Det är ett eget litet delprojekt. Vi bedömde att den tid det tar inte är motiverad för ett demoprojekt med begränsad exponering, och valde att prioritera containerisering och deployment istället.

**Mildrande kontroller:**

- JWT-autentisering krävs för alla meningsfulla åtgärder. Ett falskt konto kan inte göra skada utan att logga in, och inloggning kräver rätt lösenord för den e-postadress som registrerades.
- Rate limiting på `/register`-endpointen begränsar hur snabbt automatiserade registreringar kan ske.
- `REGISTRATION_ENABLED`-miljövariabel (operationell kontroll): sätt `REGISTRATION_ENABLED=false` i Railway och trigga en redeploy för att stänga registrering helt utan kodändring. Default är `true` — om variabeln inte sätts är registrering öppen. Användbart när appen körs som demo och inga nya konton ska kunna skapas.

**Hantering:** Dokumenterat medvetet riskval. Samma princip som för T1: vi identifierar hotet, väger alternativet och motiverar beslutet. Det är vad *risk acceptance* innebär i säkerhetsarbete. Om projektet hade gått i skarp produktion med riktiga användare hade e-postverifiering varit ett krav.

---

## Vad som redan är väl skyddat

Joinly har en solid säkerhetsbas sedan kurs 2.

| Säkerhetsåtgärd | Skyddar mot |
|-----------------|-------------|
| Production guard, kastar fel om default `JWT_SECRET` används | Svag JWT-secret (S1) |
| Token blacklist i databas vid logout | Tokenstöld (S2) |
| bcrypt med 12 salt rounds | Brute force av lösenord |
| Dummy hash vid misslyckad login (konstant exekveringstid) | Timing-baserad user enumeration |
| Samtliga DB-queries parameteriserade | SQL injection (T2) |
| ACL whitelist för tabell/fältnamn i ownership-kontroll | SQL injection via ACL (T2) |
| Helmet standard-CSP + övriga security headers (X-Frame-Options m.fl.) | XSS, clickjacking (T1) |
| CORS-whitelist (ej wildcard) | Cross-origin-attacker |
| ACL "secure by default", nekar om ingen regel matchar | Obehörig åtkomst |
| ACL ownership-kontroll (`creator_user_id = req.user.id`) | ID-manipulation (E2) |
| UUID på alla primärnycklar | Enumeration |
| npm audit i CI, blockerar HIGH/CRITICAL | Supply chain-attacker (T4) |
| HTML-taggar blockeras i chat och events (backend + frontend) | Stored XSS |
