# Mötesprotokoll 27e januari 15.00 - hela teamet

Vi pratar om lite olika saker som berör allt från hur applikationen skall fungera till hur vi ska forma vår arbetsprocess.

Event är ett koncept som kommer vara centralt inom applikationen. Event kan vara återkommande eller enstaka tillfälle.

Hur jobbar vi med prio av vad vi ska göra? hur markerar vi upp prioriteringar kontra andra typer av kategorisering hur vi ska göra?

Vi skapar en kategori som heter G-Betyg som vi använder för att flagga upp det som anser är krav för att nå godkänt-nivå på projektet.

I övrigt prioriterar vi p0, p1, osv där p0 är högst prioriterat.

Vi går igenom de User Stories som vi har skapat och markerar vilka som är G-Betyg-nivå och hur vi i övrigt prioriterar dem

Hur ska vi prioritera teknik med tanke på bygga snabbt jämfört med att bygga för att det skall kunna deployas framåt. Exempel: deployad databas eller börja småskaligt med t.ex SQLite. Vi landar i att börja enkelt tekniskt för att få en fungerande PROC av vad vi vill åstadkomma. Dock förbered med abstraktion av databaskoppling så att steget över inte blir för stort.

Vad använder vi för teknik? Node.js och React. Vi bygger i TypeScript

Sätter vi upp sprintar? Behöver vi det? Hjälper det oss? troligen inte. Utgångspunkten är att vi alla jobbar på så fort vi kan med de stories som vi har flaggat som g-betyg.
