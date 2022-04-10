# Progressive Enhancement

## Wat is een Progressive Enhancement?
Een Progressive enhancement zorgt ervoor dat de ervaring van de gebruiker wordt verbeterd. Dit kan je doen door middel van het geven van feedback of door een functie makkelijker te maken. Wanneer je de JavaScript op een site uit doet zou de site nog steeds moeten werken en de content is nog steeds te zien, alleen wordt de functie minder makkelijk. De site zou nog steeds moeten werken. Dus een Progressive Enhancement zorgt ervoor dat de gebruikerservaring wordt verhoogd, dit doe je door gebruik te maken van client side javascript. Je kan componenten maken die ervoor zorgen dat de gebruikservaring verhoogd wordt.

## Voorbeelden van Progressive Enhancement en websites die gebruik maken van JS.
### Netflix
#### Met JS
Een goed voorbeeld van een site die gebruik maakt van JS en Progressive Enhancements is Netflix. Wanneer de gebruiker over een film of serie hovert worden de thumbnails vergroot en ziet de gebruiker meer informatie zoals het aantal seizoenen. Ook kan je informatie te zien krijgen op de hoeveel minuten jij bent en welke aflevering. 
<img width="556" alt="Schermafbeelding 2022-04-10 om 09 38 19" src="https://user-images.githubusercontent.com/90198801/162607856-3172fa14-219c-47ca-ae67-225e78e763a0.png">
#### Zonder JS
Zonder javaScript werkt Netflix niet goed meer. Ten eerste worden de thumbnails niet meer vergroot, maar dat is niet alles. Het hele idee van Netflix werkt niet meer. Je kan niet meer door de verschillende categorieën van films of series scrollen en wanneer je alsnog een film kiest om af te spelen wordt deze film niet afgespeeld. Netflix is dus een goed voorbeeld voor een site die javaScript nodig heeft om te werken.

### DLO Brightspace
Ook DLO is een voorbeeld van een site die zonder JavaScript niet werkt. De content wordt niet geladen en je blijft op een leeg scherm.          

<img width="754" alt="Schermafbeelding 2022-04-10 om 10 35 20" src="https://user-images.githubusercontent.com/90198801/162609893-06db1261-3f3d-4f53-af42-5e2be7357b1f.png">

## Mijn Progressive Enhancement
Mijn Progressive Enchancement is een filter in een kaart en bij alle landen. Wanneer JavaScript aan staat kan je filteren door een naam in de kaart te zoeken en het land te bekijken, dan krijg je bij het land dat je bekijkt het gepaste land met informatie te zien in de lijst. Wanneer je wilt filteren zonder op de kaart te kijken zijn er een aantal opties, je kan de naam zoeken, in een regio of een taal. Wanneer de iemand geen JavaScript aan heeft staan kan hij over gaan op een CSS filter, hierdoor heeft hij minder goede opties maar kan hij alsnog door de landen heen filteren. 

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