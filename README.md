# Live parkeerhulp Rotterdam

Statisch parkeerdashboard voor vier P+R-locaties en zes centrumgarages rond Delftseplein 17.

## Website publiceren

Ga naar **Settings → Pages** en kies:

- Source: **Deploy from a branch**
- Branch: **main**
- Folder: **/ (root)**
- Klik **Save**.

Na de eerste geslaagde publicatie is de website bereikbaar op https://madneo.github.io/Live-parkeerhulp-rotterdam/.

## Werking

`index.html` bevat de volledige website. Geen installatie, API-sleutel of build nodig. Open de website met internettoegang. De gemeentelijke feed wordt iedere 60 seconden opgehaald zolang de pagina zichtbaar is.

## Versie 2.0 — 20 december 2026

Vraag bij het openen de twee kleine gemeentelijke kaartlagen parallel op. Gebruik https://kaartlaag.rotterdam.nl/api/layers/15249.json voor P+R en https://kaartlaag.rotterdam.nl/api/layers/15288.json voor gemeentelijke garages. Toon elke groep zodra haar cijfers binnen zijn. Bij fouten of ontbrekende waarden mag één gedeelde aanvraag naar https://kaartlaag.rotterdam.nl/api/maps/38.json de ontbrekende tellingen aanvullen. Gebruik dezelfde vijf locatie-ID’s en valideer capaciteit en vrije plaatsen per locatie.

Bewaar alleen de vijf tellingen met ontvangsttijd lokaal. Toon ze bij terugkeer uitsluitend als ze minder dan 60 seconden oud zijn met het label ‘Eerder opgehaald’. Vraag direct nieuwe cijfers op. Laat verouderde of mislukte tellingen weg uit de totalen. Houd uitgeklapte garage-informatie open bij updates. Laad de lettertypen zonder de eerste weergave te blokkeren en gebruik het originele MKW-logo in verkleind WebP-formaat. Behoud de compacte mobiele indeling en het actuele aantal zoekresultaten.

Livekoppeling: P+R Meijersplein, Blijdorp, Alexander, Kralingse Zoom en Schouwburgplein I. Ontbrekende tellingen blijven onbekend; bij fouten worden eerdere tellingen niet als actueel getoond. De bron vermeldt geen meettijdstip. Ontvangsttijd is geen meettijd.

De overige garages tonen beschikbare statische capaciteit en bronlinks. Q-Park Weena heeft een afgeschermde RDW-feed. ParkBee Holiday Inn Express toont numerieke reserveringsbeschikbaarheid per gekozen boekingsperiode. De API ondersteunt geen rechtstreekse browseraanvraag vanaf GitHub Pages; de kaart verwijst daarom naar de ParkBee-detailpagina. Deze aantallen worden niet als fysieke livebezetting in de totalen opgenomen. Voor de overige commerciële garages is geen openbare numerieke telling gevonden.

Schouwburgplein I is aangenomen bij het aangeleverde adres Schouwburgplein 2; de gemeente noemt Schouwburgplein 22. Central Plaza vermeldt bij de exploitant Kruisstraat 13 in plaats van het aangeleverde nummer 17.

Capaciteiten uit de livefeed kunnen afwijken van fysieke capaciteit op informatiepagina’s. Vrij en capaciteit worden voor de meters steeds uit dezelfde feed gebruikt.

## Publicatie controleren

Controleer na een wijziging onder **Actions** de nieuwste run van `pages build and deployment`. De publicatie is pas geslaagd als ook de stap `deploy` groen is. Een geslaagde `build` alleen betekent nog niet dat de nieuwe versie online staat.

Open daarna de website en vernieuw met **Ctrl + F5** om de gepubliceerde versie te controleren. Een run met status `Queued` is nog niet gepubliceerd.
