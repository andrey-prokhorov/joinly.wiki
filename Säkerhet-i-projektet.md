# Säkerhet i projektet

### Backend
- Alla skyddade endpoints kräver en `Authorization`-header med JWT-token.
- Brute-force skydd: inloggningsförsök tar lika tid för användaren som finns & ej finns i db
- Rate limiter per email-adress vid Login (skyddar mot distribuerade attacker)
- Max längd på lösenord - skydd mot DoS (resursförbrukning). Hashning (bcrypt/argon2/scrypt) är medvetet dyr. Om en angripare skickar extremt långa lösenord (t.ex. flera MB) servern måste läsa/parsa hela strängen.
- Roller ?
- Alla endpoints testas med newman på varje PR
- npm audit på varje PR

### Frontend
- Roller ?
- Enhetstester och  end-to-end-testning körs på varje PR 
- npm audit på varje PR


### PLAN

- loggning (hitta avvikande beteende, exception)
- tips om att installera "Sos Alarm 112" inför events