# Dokumentation arbetsprocess

## Git-workflow

Vi arbetar med **feature branches** som mergas till `main` via pull requests.

### Flöde

1. Skapa feature branch från `main` (t.ex. `feature/event-registration`, `fix/acl-rules`)
2. Utveckla och committa lokalt
3. Pusha branch och skapa PR
4. CI körs automatiskt (lint, build, audit, tester)
5. **Copilot Code Review** körs automatiskt på varje PR (se nedan)
6. Teammedlem reviewar PR
7. Merge till `main` efter godkännande

### Branch protection

`main` är skyddad med:
- Kräver godkänd PR-review
- Kräver att CI-pipeline passerar
- Inga direkta pushes till main

### Commit-konventioner

Vi använder **Conventional Commits**:

```
feat(auth): add login endpoint
fix(api): handle missing email in register
test(auth): add Newman tests for SQL injection
docs(api): update security documentation
chore(ci): fix Newman test runner in pipeline
```

## CI/CD-pipeline

GitHub Actions körs automatiskt vid push och PR. Vi har tre separata workflows:

### api-ci.yml (Backend)

Tre parallella jobb:

| Jobb | Vad det gör |
|------|-------------|
| **api-audit** | `npm audit` - blockerar vid HIGH/CRITICAL sårbarheter |
| **api-lint-build** | Biome lint + TypeScript-kompilering |
| **api-integration-tests** | Startar server, kör 8 Newman-testsamlingar (104 requests, 208 assertions) |

### app-ci.yml (Frontend)

- Lint (Biome)
- Build (Vite produktion)

### app-playwright.yml (E2E)

- Playwright end-to-end-tester mot frontend

### Copilot Code Review

GitHub Copilot körs som automatisk reviewer på varje PR och ger feedback på kodkvalitet, säkerhet och best practices.

Vi har konfigurerat Copilot med projektspecifika instruktioner i `.github/copilot-instructions.md` som styr vad Copilot ska fokusera på vid review - t.ex. säkerhetskontroller, TypeScript-konventioner och vår projektstruktur. Detta gör att Copilot-feedback blir relevant för just vårt projekt istället för generisk.

## Lokal kvalitetskontroll

Innan commit kör vi:

1. **Lint** - `npm run lint`
2. **Build** - `npm run build`
3. **Tester** - `npm run test:api`
4. **Copilot Code Review lokalt** - Vissa i teamet körde även Copilot review i VS Code på uncommitted changes innan push, för att fånga problem innan PR istället för efter
5. **Säkerhetsaudit** - Kontroll av secrets, npm audit, .env

## Arbetsuppdelning

Vi strävade efter att dela upp arbetet i **feature slices** (vertikala delar). I praktiken fick vissa teammedlemmar mer fokus på backend och andra mer på frontend, men vi koordinerade via PR-reviews och regelbundna möten.

- GitHub Issues och Projects användes för att spåra arbete
- User Stories bröts ned till tasks
- Se [Mötesprotokoll](Mötesprotokoll) för löpande processdokumentation
