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
- Ook zou je data kunnen verkrijgen op deze manier:
<img width="379" alt="Schermafbeelding 2022-03-14 om 23 23 21" src="https://user-images.githubusercontent.com/90198801/158270776-2f85ab94-c33a-4ae8-a6f1-3c9cb230a310.png">
<img width="467" alt="Schermafbeelding 2022-03-14 om 23 23 47" src="https://user-images.githubusercontent.com/90198801/158270835-842ea958-d977-4f08-918f-90f430adbc1e.png">




