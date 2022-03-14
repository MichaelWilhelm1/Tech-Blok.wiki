# Templating

## EJS Templating engine

Met een templating Engine kan je dynamische data in een statische HTML pagina zetten. Het is handig wanneer je grote applicaties met veel pagina's maakt kan je handig gebruik maken van een templating Engine. Je kan content herhalen zoals de header, head en de footer.

## Mijn keuze EJS
Ik heb gekozen voor EJS omdat het makkelijk en snel te leren is. J maakt gebruik van tags `<% %>`

## Installatie
Om de template engine te installeren volg je de volgende stappen.
- Zet in je terminal: `npm Install ejs`
- Zet in je javascript: `app.set('view engine', 'ejs');`
- `Maak een mapje 'views' aan en zet daar al jouw ejs bestanden (ipv .html maak je er .ejs van )`
- Nu zou je bijvoorbeeld een header kunnen maken in een header.ejs bestand. En die kan je vervolgens linken op deze manier in al jeansere bestanden: `<%- include('includes/head'); -%>`


