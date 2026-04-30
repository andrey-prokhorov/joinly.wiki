# Incidenthantering

> Skapad: 2026-04-28
> Relaterat: [Kurs3-Loggning](Kurs3-Loggning) · [Kurs3-STRIDE](Kurs3-STRIDE)

---

> **Loggretention:** Railway Hobby-plan sparar loggar i 7 dagar, Pro-plan i 30 dagar. Incidenter som upptäcks senare än så kan inte utredas via Railway-loggar.

## Filosofi

Joinly har aktiv nedtidsövervakning via Uptime Kuma med Discord-alert. För loggbaserad alerting (t.ex. larm när säkerhetshändelser upprepas) har vi medvetet valt att inte implementera det inom projektets tidsram, men det är inte ett kunskapsgap. Pino är designat för att skicka strukturerade JSON-loggar via HTTP streams till externa system, och vi har praktiskt testat och verifierat att det mönstret fungerar. Det är ett naturligt nästa steg för en produktionssättning.

Det vi har på plats som möjliggör incidentdetektering och utredning:

- **Uptime-övervakning** (Uptime Kuma): en extern agent utanför Railway pingar `/api/health` och app-URL:en kontinuerligt och skickar Discord-alert om de slutar svara. Uptime Kuma körs som en Docker-container på en separat VPS — ett medvetet val för att övervakningsverktyget inte ska dela öde med det det övervakar. Om Railway går ner fortsätter Uptime Kuma att köra på sin egen server och skickar alert. Statussida: https://uptime.coderebel.se/status/joinly
- **Metrics-dashboard** (Railway Observability): visar CPU, minne och kostnad för både API och App i realtid. Nås via Observability-fliken i Railway-projektet. Användbart för att snabbt se om en incident beror på resursutmattning.
- **Strukturerad loggning** (Pino): varje autentiseringsförsök, behörighetsvägran och serverfel skrivs som JSON till stdout och fångas av Railway
- **Rate limiting**: brute force-attacker mot `/api/auth/login` blockeras automatiskt efter 10 försök per 15 minuter per IP, och 5 försök per 15 minuter per e-postadress
- **Token blacklist**: utloggade JWT:er registreras i databasen och kan inte återanvändas
- **Newman API-tester**: kan köras manuellt för att verifiera att säkerhetskontrollerna fungerar korrekt efter en incident

---

## Hur man läser loggarna

> Railway-dokumentation: [Observability / Logs](https://docs.railway.com/observability/logs)

**Railway Log Explorer (rekommenderat för incidentutredning):**
1. Öppna [Railway-projektet](https://railway.app)
2. Klicka på **Observability** i toppmenyn
3. Välj rätt miljö och tidsintervall
4. Använd Railway filtersyntax för att söka: `@attribute:value`

OBS: Loggvyn under ett enskilt projekt visar en förenklad textvy. Log Explorer under Observability visar full JSON med sökbara fält.

**För att se loggar för ett specifikt deploy (build/runtime-fel):**
1. Klicka på `api`-servicen
2. Välj **Deployments** och klicka på aktuellt deploy
3. Loggar visas direkt utan filtrering

> Loggar rensas inte vid redeploy. Varje deployment behåller sina egna loggar inom retentionsfönstret. Det går alltså att gå tillbaka och undersöka ett krasch-deploy även efter att man redan rullar tillbaka till en fungerande version.

**Viktiga filter att använda i Log Explorer:**

Pinos loggfält hamnar under `attributes` i Railway och är sökbara med `@fältnamn:värde`.

| Filter | Vad det visar |
|--------|---------------|
| `@event:login_failed` | Misslyckade inloggningsförsök |
| `@event:login_success` | Lyckade inloggningar |
| `@event:acl_denied` | Behörighetsvägran (403) |
| `@event:server_error` | Ohanterade serverfel (500) |
| `@httpStatus:429` | Rate limit nådd |
| `@ip:1.2.3.4` | Alla requests från en specifik IP |

**Exempel: sökning på `@event:login_success` i Log Explorer**

En träff ser ut så här:

```json
{
  "message": "",
  "severity": "info",
  "attributes": {
    "ip": "157.52.122.39",
    "time": 1777363944442,
    "service": "joinly-api",
    "event": "login_success",
    "userId": "584c2e8d-061a-42d8-a3bf-8649e0f69680",
    "role": "user",
    "path": "/api/auth/login",
    "method": "POST",
    "level": "info"
  },
  "tags": {
    "project": "71deb9f3-6dc8-464a-9c42-54926128b8b4",
    "environment": "d9331cf8-2a3c-4d87-b8da-7f30fe3758e5",
    "service": "eda5f1ac-6cd7-4c26-91bc-e98a7a450c15",
    "deployment": "eff7895d-2ecd-445d-b47c-15a8bd814165",
    "replica": "114f32f6-ac34-4857-9b2a-c350916d698e"
  },
  "timestamp": "2026-04-28T08:12:31.827474034Z"
}
```

Vid en brute force-incident ersätter du `login_success` med `login_failed` och tittar på `attributes.ip` och `attributes.userId` för att identifiera källan.

---

## Playbook 1: Brute force mot inloggning

**Symptom:** Många misslyckade inloggningsförsök, möjligen 429-svar i loggen.

**Steg:**

```
1. Öppna Railway → Observability → Log Explorer

2. Filtrera: @event:login_failed
   - Titta på "ip"-fältet: varierar det eller är det samma adress?
   - Filtrera på specifik IP: @event:login_failed @ip:1.2.3.4
   - Titta på "email"-fältet: riktas attacken mot ett specifikt konto?

3. Verifiera att rate limiting är aktivt:
   - GET https://api-production-4072.up.railway.app/api/health
   - Ska returnera 200. Om servern inte svarar alls, se Playbook 3.

4. Om rate limiting fungerar (429 dyker upp i loggen):
   - Attacken är redan begränsad. Dokumentera IP-adressen.
   - Bedöm om det rörde sig om ett faktiskt intrångsförsök eller en felkonfigurerad klient.

5. Om ett konto verkar komprometterat (login_success efter många login_failed):
   - Revokovera tokens för kontot manuellt:
     Kör i Railway-konsolen eller via en temporär admin-endpoint:
     INSERT INTO token_blacklist (token, expires_at) VALUES ('<token>', datetime('now', '+1 day'));
   - Informera kontoinnehavaren.

6. Post-mortem:
   - Var rate limiting konfigurerat rätt? (max: 10/15 min per IP, 5/15 min per email)
   - Täcker rate limiting alla auth-endpoints, inklusive /api/auth/register?
   - Bör vi sänka gränserna eller lägga till CAPTCHA?
```

---

## Playbook 2: Misstänkt SQL injection

**Symptom:** Ovanliga tecken i loggar (`'`, `--`, `;`, `UNION`, `SELECT`), eller en endpoint som beter sig oväntat.

**Steg:**

```
1. Öppna Railway → Observability → Log Explorer

2. Sök efter requests med specialtecken i URL:
   - Filtrera på statuskod för avvisade requests: @httpStatus:400
   - Titta på "url"-fältet i resultaten
   - Tecken som ', --, ;, UNION, SELECT, OR 1=1 är röda flaggor

3. Verifiera att databasen är intakt:
   GET https://api-production-4072.up.railway.app/api/health
   Ska returnera { "status": "ok" }

   Kontrollera att events är åtkomliga:
   GET https://api-production-4072.up.railway.app/api/events
   (kräver Authorization-header med giltig JWT)

4. Kör Newman SQL injection-testsamlingen lokalt:
   cd joinly/api
   npm run test:api
   Samlingen "sql-injection" täcker 11 attackvektorer med 40 assertions.
   Om något test misslyckas som tidigare passerat, identifiera vilket endpoint.

5. Om ett endpoint är sårbart:
   - Identifiera routen i api/src/routes/
   - Verifiera att better-sqlite3 prepared statements används (parametrar som ? inte strängkonkatenering)
   - Patcha → kör lint + build + tester → redeploy

6. Post-mortem:
   - Vilken validator saknades eller var otillräcklig?
   - Uppdatera api/src/utils/validators.ts
   - Lägg till ett Newman-test specifikt för den attackvektorn
```

---

## Playbook 3: Applikationen svarar inte

**Symptom:** Discord-alert från Uptime Kuma, eller `/api/health` returnerar inte 200.

**Steg:**

```
1. Öppna Railway → api-servicen → Deployments
   - Är senaste deployment grön eller röd?
   - Är det ett deploy-fel eller ett runtime-fel?

2. Om deployment är röd (byggfel eller scanningfel):
   - Öppna GitHub Actions → senaste körning på pal/deploy-branchen
   - Vilket steg misslyckades? (build, trivy-scan, grype-scan, railway-redeploy)
   - Åtgärda och pusha en ny commit

3. Om deployment är grön men appen svarar inte (runtime-krasch):
   - Öppna Railway → Observability → dashboard och kontrollera CPU och minne
     Onormalt hög CPU eller minne kan förklara varför servicen inte svarar
   - Öppna Log Explorer och filtrera: @event:server_error
   - Sök även efter stack traces: "Error" OR "TypeError" OR "SQLITE"
   - Vanliga orsaker: databasfil låst, miljövariabel saknas, port-konflikt

4. Snabb återställning:
   - I Railway: öppna api-servicen → Deployments → välj föregående deployment → "Redeploy"
   - Detta rullar tillbaka till föregående fungerande version inom ~30 sekunder
   - Loggarna från det kraschade deployet försvinner inte. Gå tillbaka till det deployets loggvy efteråt för att utreda orsaken.

5. Post-mortem:
   - Vad utlöste kraschen?
   - Saknas det en miljövariabel i Railway Variables?
   - Behöver vi en HEALTHCHECK-timeout-justering i Dockerfilen?
```

---

## Playbook 4: Okända användare registrerar sig

**Symptom:** Okända konton dyker upp i systemet, eller rapporter om suspekta deltagare på events.

**Bakgrund:** Joinly saknar e-postverifiering vid registrering — ett medvetet val inom projektets tidsram. Se [Vad vi inte har](#vad-vi-inte-har-medvetna-beslut). Registrering kan stängas av via miljövariabel.

```
1. Stäng registrering omedelbart:
   - Öppna Railway → api-servicen → Variables
   - Sätt REGISTRATION_ENABLED=false
   - Railway startar om servicen automatiskt inom ~10 sekunder
   - Nya registreringsförsök får 403 med meddelandet "Registrering är stängd."

2. Granska befintliga konton:
   - GET /api/events för att se om okända konton är anmälda till events
   - Kontakta [ansvarig för databasåtkomst] om specifika konton behöver tas bort direkt i DB
     (det finns ingen delete-user-endpoint i API:et)

3. Bedöm om registrering ska öppnas igen:
   - Presentation eller demo: håll REGISTRATION_ENABLED=false efteråt
   - Normalt läge: sätt tillbaka till true när situationen är kontrollerad

4. Post-mortem:
   - Var flaggan oavsiktligt påslagen?
   - Bör vi lägga till e-postverifiering i en framtida version?
```

---

## Kontaktvägar och rollfördelning

| Situation | Primäransvarig | Backup |
|-----------|---------------|--------|
| API-problem, logganalys | [ansvarig för backend] | [backup] |
| Railway-deployment | [ansvarig för deployment] | (ingen) |
| Frontend-problem | [ansvarig för frontend] | [backup] |
| CI/CD-pipeline | [ansvarig för CI/CD] | [backup] |
| Databasfrågor | [ansvarig för backend] | (ingen) |

---

## Vad vi inte har (medvetna beslut)

**Loggbaserad alerting:** Vi har Uptime Kuma för nedtidsövervakning, men ingen regelbaserad alerting kopplad till Pino-loggarna, t.ex. larm vid 10 `login_failed` på 5 minuter från samma IP.

Pino är designat för att skicka strukturerade JSON-loggar via HTTP streams till externa system (Grafana, Datadog, Betterstack). Vi har praktiskt testat och verifierat att det mönstret fungerar i ett annat system (Pino till HTTP stream till aktiv statusövervakning), men valde att inte implementera det i Joinly inom ramen för kursen. Beslutet är inte en kunskapsbrist utan en medveten tidsprioritering.

**E-postverifiering vid registrering:** Joinly verifierar inte att en e-postadress faktiskt tillhör den som registrerar sig. Vem som helst kan skapa ett konto. Mitigation är `REGISTRATION_ENABLED=false` i Railway Variables, vilket stänger endpointen direkt utan redeploy. Default är `true` — om variabeln inte sätts är registrering öppen. Se Playbook 4.

**Formell staging-miljö:** Vi kör dev lokalt och prod på Railway. Rollback via Railway-konsolen är vår staging-ekvivalent vid akuta incidenter.
