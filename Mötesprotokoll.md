# Mötesprotokoll - Tisdag 28 april
Genomgang av projekt och underlag inför presentation

# Mötesprotokoll - Torsdag 23 april

* deploy gitops GH Actions -> Docker -> Railway
* Docker Hub och GHCR

# Mötesprotokoll - Tisdag 21 april

Agenda idag:
* Loggning med Pino
* STRIDE
* Loggning med Pino
* dockerfile och deploy
* Repot har flera gmala branches?

# Mötesprotokoll - Onsdag 16 april

vi går ingeom Slutprojektet + Workshop
diskuterar tidplan, kravspec, nuvarande projekt status
Plattform för deploy - railway som vi har nu, vercel eller AWS.

# Mötesprotokoll - Onsdag 19 mars

* Retro på förra
* Genomgång på nya projektet - Slutprojektet

# Mötesprotokoll - Tisdag 3 mars
Genomgång inför redovisning

# Mötesprotokoll - Torsdag 26 februari

Diskuterar bland annat: 
* Seed funktionen av DB vid start
* Test av backend -> DB
* SQL injection och sanatize på endpoints
* 'Kan inte anmäla user'
* 'Alla kan skriva och läsa i en grupp'
* CI tester API


# Mötesprotokoll - Torsdag 19 februari


* Redovisning: datum/tid, inlämning och muntligt? 
* Krav för uppgiften
* Tester frontend
* env hantering

Pratar redovisning, projektet, vad har vi missat mm. Vilken nivå ska vi ha.
- Demo av chat funktionen.

Vi pratar kring API’et - express och REST

BDD / beteendebeskrivningar – scenarier som grund för utveckling och test

SQL injection, OWASP top 10

# Mötesprotokoll - Tisdag 10 februari
Diskuterar:
* superadmin
* hur chat ska byggas
* försöka undvika merge konflikter
* löpande dokumentation - speciellt för [säkerhet](https://github.com/andrey-prokhorov/joinly/wiki/S%C3%A4kerhet-i-projektet)
* underlag för säkerhet: IMY beslut ang SportAdmin 260126 . I pdf rapporten finns detaljerna, https://www.imy.se/tillsyner/sportadmin-i-skandinavien-ab/

# Mötesprotokoll - Torsdag 5 februari

* Scope på leveransen
* User Stories
* Prioritering
* Vem gör vad
* MUI
* Co pilot i repot

Databas
Seed data - Fake user

* Events i DB - registrera events
* Swagger för node -  lista API points
* Eventet har en tid: start och stop
* Event definitionen
* Namn

Chat funktion inom ett Event - viktig

# Mötesprotokoll - Torsdag 29 januari

Vi diskuterar fördelar med 'issues' och prioriteringar. 

Pratar om pros/cons med arbetssätt och vilka saker vi ska beskriva som scenarier och vilka vi skippar. 

Kommer fram till att det kan begränsa oss framåt men att det är helt ok att göra själv. Kan underlätta vid testning. 

Vi pratar om att arbete sker vardagar, inte helg.

Bara att höra av sig till gruppen om det är något. 


# Mötesprotokoll - Tisdag 27 januari

Vi pratar om lite olika saker som berör allt från hur applikationen skall fungera till hur vi ska forma vår arbetsprocess.

Event är ett koncept som kommer vara centralt inom applikationen. Event kan vara återkommande eller enstaka tillfälle.

* Hur jobbar vi med prio av vad vi ska göra? hur markerar vi upp prioriteringar kontra andra typer av kategorisering hur vi ska göra?

Vi skapar en kategori som heter G-Betyg som vi använder för att flagga upp det som anser är krav för att nå godkänt-nivå på projektet.

I övrigt prioriterar vi p0, p1, osv där p0 är högst prioriterat.

Vi går igenom de User Stories som vi har skapat och markerar vilka som är G-Betyg-nivå och hur vi i övrigt prioriterar dem

Hur ska vi prioritera teknik med tanke på bygga snabbt jämfört med att bygga för att det skall kunna deployas framåt. Exempel: deployad databas eller börja småskaligt med t.ex SQLite. Vi landar i att börja enkelt tekniskt för att få en fungerande PROC av vad vi vill åstadkomma. Dock förbered med abstraktion av databaskoppling så att steget över inte blir för stort.

* Vad använder vi för teknik? Node.js och React. Vi bygger i TypeScript

* Sätter vi upp sprintar? Behöver vi det? Hjälper det oss? troligen inte. Utgångspunkten är att vi alla jobbar på så fort vi kan med de stories som vi har flaggat som g-betyg.

User Stories
* Vid mötet gick vi igenom lista med förslag på User Stories som Andrey tagit fram tidigare. Vi satte upp struktur i Github Projects för att hantera Epics, User Stories och tasks. Vi skapade också upp User Stories baserat på förslagen och grupperade dem i Epics.
Vi diskuterade lite kort kring hur en User Story bör se ut och vad den skall täcka:
Hur ska vi tänka med format på User Stories och tasks. Vad beskriver en user story? När kommer teknikval och specifika utvecklingsrelaterade termer in i kravspecen.


# Mötesprotokoll - Torsdag 22 januari

Syfte: Återkoppling efter föreläsning på onsdag

På mötet så pratade vi om vad som sagts angående projektet på onsdagens föreläsning samt efterföljande kort möte med Benjamin.

* Huvudfokuset i mötet blev därefter val av verktyg för kravhantering och skapandet av user stories och hur de sedan kopplas till användbara taskt för utveckling. Vi pratade också en del om teknikval för utveckling av applikationen och vi kom fram till (vilket vi hade pratat snabbt om även innan mötet) att vi bygger Backend/API i node.js och att vi bygger frontend i React. Vi landade i de teknikvalen då samtliga i projekt-gruppen antingen är hyffsat bekanta med teknikerna eller är sugna på att sätta sig mer in i dessa.

* VI gick också över i att prata lite om hur vi ska tänka kring scopet på applikationen. Vad är möjligt att bygga med tanke på den ganska begränsade tiden vi har att använda och även hur detta ska påverka kravarbetet. Ska vi krava endast det som är rimligt att bygga eller kan scopet för kraven vara större men med den vetskapen att det inte kommer att hinna implementeras

* Vi pratade om teknikval som node, react, material UI och repot skapas. Bestämmer oss för GH Projects.

# Mötesprotokoll - Tisdag 20 januari

* Vi pratar om frågor kring vad vi som team behöver och vårt ansvar inom teamet. 
* Diskuterar för- och nackdelar med Scrum, Trello, GH Projects mfl.
* Vår deadline, stressfaktorer, MVP delar osv.