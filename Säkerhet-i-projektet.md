# Säkerhet i projektet

Beskrivning av grundläggande skydd av data, identitet och åtkomst:

### Backend
- Alla skyddade endpoints kräver en `Authorization`-header med JWT-token.
- Brute-force skydd: inloggningsförsök tar lika tid för användaren som finns & ej finns i db
- Rate limiter per email-adress vid Login (skyddar mot distribuerade attacker)
- Max längd på lösenord - skydd mot DoS (resursförbrukning). Hashning (bcrypt/argon2/scrypt) är medvetet dyr. Om en angripare skickar extremt långa lösenord (t.ex. flera MB) servern måste läsa/parsa hela strängen.
- Användare har olika roller som ger tillgång till olika delar av information. (**TODO: Mer info**)
- Alla endpoints testas med newman på varje PR
- npm audit på varje PR

### Frontend
- Roller? **TODO**
- Enhetstester och  end-to-end-testning körs på varje PR 
- npm audit på varje PR


### Fysisk säkerhet

- Bara registrerade användare ser events
- Uppmaning att installera "Sos Alarm 112" inför events

### PLAN

- loggning (hitta avvikande beteende, exception)