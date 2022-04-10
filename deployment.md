# Deployment
Om de website die ik heb gemaakt met node.js te deployen heb ik Heroku gebruikt. Met Heroku kan je apps of sites die gebruik maken van allerlei verschillende talen deployen. In dit geval maakt de app gebruik van node.js.

Ik heb mijn Heroku account en de repo aan elkaar gekoppeld. Door deze twee aan elkaar te koppelen kan ik na het maken van een update in mijn app, deze update naar GitHub sturen. Doordat Heroku gekoppeld is aan deze repo kan ik met 1 knop de app ook meteen op Heroku updaten. 
Mijn app kan je vinden met deze link: https://blok-tech-michael.herokuapp.com

## Hoe werkt Heroku
- Eerst maak je een account aan op Heroku (dit is gratis).
- Op Heroku koppel je jouw GitHub account.
- Na het koppelen van Heroku met GitHub zoek je de repository die je wilt koppelen. 
- Maak een procfile aan, hier start je de app mee op wanneer je naar Heroku gaat. `Web: NPM start`
- Zet de database settings net zoals in de .env file

Zie hier de app: [Heroku app](https://blok-tech-michael.herokuapp.com)