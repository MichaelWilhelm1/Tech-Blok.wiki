# Component
Je kan je code overzichtelijker maken door in allemaal stukjes te hakken. Dit heb ik gedaan met mijn head en header. Deze heb ik gemaakt en kan ik door EJS in elke EJS bestand doen op deze manier:

<img width="281" alt="Schermafbeelding 2022-03-25 om 12 33 35" src="https://user-images.githubusercontent.com/90198801/160113483-9aad1f48-796e-491e-9185-55e0573b0851.png">

## Progressive Enhancement 
Een Progressive enhancement zorgt ervoor dat de ervaring van de gebruiker wordt verbeterd. Dit kan je doen door middel van het geven van feedback of door een functie makkelijker te maken. Wanneer je de JavaScript op een site uit doet zou de site nog steeds moeten werken en de content is nog steeds te zien, alleen wordt de functie minder makkelijk. De site zou nog steeds moeten werken.

## Progressive Enhancement
Mijn Progressive enchancement is de filter. Wanneer je JavaScript aan hebt staan kan je door middel van een filter door alle landen navigeren. Je hoeft niet door 250 landen heen te scrollen. Wanneer je JavaScript uit doet werkt het filter niet meer maar de API met landen wordt alsnog in de server gefetcht. Hierdoor kan je niet filteren en moet je dus 250 landen door scrollen die je makkelijker kunt zoeken door JavaScript aan te zetten en te filteren.

## Mijn API's
Voor dit project heb ik meerdere API's bekeken, uiteindelijk heb ik zelf 2 web API's gebruikt om het project te maken. 

### REST Countries API
De API die ik gebruikt heb is een Web API, de API die ik gebruikt heb staat public, hierdoor kan iedereen de API gebruiken. De API is REST country API. Ik heb de API gebruikt door de de data te fetchen in de server side. Dit heb ik gedaan zodat niet alle data van de 250 landen weg gaat wanneer ik JavaScript uit zou zetten. In de API staan 250 landen, elk land heeft zijn eigen informatie. De informatie over die landen zijn landnaam, vlag, regio, taal, populatie, currency, en nog veel meer andere gegevens. Ik heb voor deze API gekozen omdat ze zoveel informatie te bieden hebben. Oorspronkelijk was ik op zoek naar een API die informatie had over vakantiebestemmingen, alleen moest je voor al deze API's betalen. Vandaar dat ik een andere API heb gebruikt. 
Ik heb voor elk kaartje met behulp van EJS de data kunnen halen uit de API, zoals je in de code hieronder kunt zien staan de gegenereerde data tussen <%= %>
<img width="714" alt="Schermafbeelding 2022-04-10 om 11 32 23" src="https://user-images.githubusercontent.com/90198801/162611903-3fbe8c14-f975-4694-bf6d-963131784fdf.png">

### Mapbox
Mapbox is een API die je kan gebruiken om een kaart te maken zoals Google Maps, [Zie MapBox](https://www.mapbox.com).
Wanneer je een account aan hebt gemaakt en de stappen hebt doorlopen krijg je allemaal voorbeelden te zien.
<img width="1258" alt="Schermafbeelding 2022-04-10 om 11 38 41" src="https://user-images.githubusercontent.com/90198801/162612132-0630cce0-b7ae-4ebb-82e5-ad9dcab77170.png">

In elk voorbeeld wordt uitgelegd wat het doet en hoe je het zelf kan implementeren in je project.
<img width="660" alt="Schermafbeelding 2022-04-10 om 11 40 44" src="https://user-images.githubusercontent.com/90198801/162612204-39759ca2-4c05-4f85-9653-5a03a7303912.png">

De reden dat ik voor MapBox gekozen hebt is ook door het makkelijke gebruik, er wordt per element die je kan toevoegen duidelijk uitgelegd hoe je het kan gebruiken en wat het doet. Ook krijg je eerst een voorbeeld te zien hoe het er op jouw pagina uit komt te zien. Je zou ook zelf afbeeldingen of een style toe kunnen voegen aan jouw kaart door gebruik te maken van een programma die je voor MapBox kan installeren.

Probeer zelf javascript uit te zetten op de site: https://blok-tech-michael.herokuapp.com
.