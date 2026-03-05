# Kultur

## PR-workflow och kodgranskning

- För att merga ändringar till main behöver man skapa en PR. Man skriver i chatten att en PR är redo för review.
- Man behöver dock inte vänta på godkännande av PR utan okej att merga om man känner för det. Eventuella kommentarer kan lösas i nästa PR.
- Det är också okej att vänta på feedback om man vill ha det.

## Arbetsfördelning

Vi strävade efter att dela upp arbetet i feature slices. I praktiken fick vissa i teamet mer fokus på backend och andra mer på frontend, men alla var involverade i diskussioner kring hela stacken via PR-reviews och möten.

GitHub Projects användes som dashboard med Issues, Epics och User Stories. Vi prioriterade med labels: `G-Betyg` för krav på godkänt-nivå och `p0`/`p1` för övrig prioritering.

## Kommunikation

- Teams chat för daglig kommunikation
- Möten varje tisdag och torsdag (se [Mötesprotokoll](Mötesprotokoll))
- PR-kommentarer för kodrelaterad diskussion
- Arbete sker vardagar

## AI-stöd

Vi använde AI-verktyg som stöd i utvecklingen:

- **GitHub Copilot** - Kodförslag och PR-reviews (konfigurerat via `.github/copilot-instructions.md`)
- **Claude Code** - Kodgenerering, felsökning och dokumentation

Varje gruppmedlem ansvarar för att förstå och kunna förklara sin egen kod, oavsett om AI använts. AI ersätter inte förståelse - det är ett verktyg som effektiviserar arbetet.

## DevSecOps-kultur

Säkerhet behandlades som en del av utvecklingsprocessen, inte som en separat fas:

- Säkerhetsgranskning (`npm audit`) körs i CI vid varje PR
- Copilot Code Review innan commit fångar problem tidigt
- Lokal säkerhetsaudit (secrets, .env, git status) innan varje commit
- Säkerhetsdokumentation uppdateras löpande (se [Säkerhet i projektet](Säkerhet-i-projektet))
