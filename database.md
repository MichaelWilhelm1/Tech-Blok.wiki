# Database
Bijna alle apps maken gebruik van een database. In een database kan je allerlei gegevens opslaan, denk aan inlog gegevens van een account, een profielfoto, gegevens en nog veel meer. Deze gegevens worden via de server naar de database en ook andersom wordt het weer teruggehaald zodat jij het op je scherm te zien krijgt. Voor dit project maak ik gebruik van een MongoDB database. 

## Database opzetten
Ik maak gebruik van MongoDB, de gegevens worden op de cloud opgeslagen. Hiervoor moet je een paar stappen doen. 
Ten eerste heb je een account nodig. Dit account kan je maken op de site van MongoDB https://www.mongodb.com. 

Als tweede stap moet je MongoDB Compass installeren. Hierin kan je jouw database beheren en instellen. https://www.mongodb.com/products/compass

Op de site kan je een database aanmaken door op create te drukken. Hier kies je voor dedicated cluster.
<img width="918" alt="Schermafbeelding 2022-03-22 om 16 01 25" src="https://user-images.githubusercontent.com/90198801/159512580-6603b49a-4b2b-4940-ad4d-475c1f00134a.png">
 
Wanneer je dat hebt gedaan kan je kiezen om te connecten met MongoDB Compass.
<img width="780" alt="Schermafbeelding 2022-03-22 om 16 02 32" src="https://user-images.githubusercontent.com/90198801/159512817-f36841e5-730f-4c5f-a690-fdd3ab960499.png">
Kopieer de connection string en zet die in MongoDB Compass. 

## Server connecten met de database. 
Wanneer je jouw server wilt connecten met de database heb je een .env bestand nodig. Bij DB_URI zet je de connection string van jouw database. Bij DB_NAME zet je de naam van welke database jij wilt connecten.
<img width="705" alt="Schermafbeelding 2022-03-22 om 16 05 55" src="https://user-images.githubusercontent.com/90198801/159513549-73ecb81a-0358-4e47-8d14-29e21a08730c.png">

In jouw app.js of server.js zet je vervolgens de volgende code:
<img width="330" alt="Schermafbeelding 2022-03-22 om 16 08 17" src="https://user-images.githubusercontent.com/90198801/159514039-5a3b65fa-6b37-4a9c-ba6f-4a8d45168269.png">

Om je database nu te connecten met de server gebruik je de volgende code:
<img width="385" alt="Schermafbeelding 2022-03-22 om 16 09 12" src="https://user-images.githubusercontent.com/90198801/159514215-9c82ee2a-2eca-4928-a35c-491b171cf933.png">

Je zou kunnen checken of je database geconnect is door deze code toe te voegen en daarna je server te runnen.
<img width="570" alt="Schermafbeelding 2022-03-22 om 16 09 55" src="https://user-images.githubusercontent.com/90198801/159514351-7a57f5f3-434a-41eb-b06a-91b8339a39aa.png">


 