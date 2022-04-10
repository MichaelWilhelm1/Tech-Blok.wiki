# Gulp
Het minifyen van code doe je zodat het laden van een site minder lang duurt. Je maakt de code korter door onnodige regels en spaties uit de code te halen. Er zijn verschillende Minify(uglify voor JS) tools die je kan gebruiken. Een paar voorbeelden van populaire tools zijn Grunt, Gulp, Parcel en Babel. Ook zou je een website kunnen gebruik genaamd minifier.org, [Kijk hier](https://www.minifier.org). Op deze site kan je jouw CSS of JS code plakken en dan wordt het automatisch verkleind. 

Zelf heb ik ervoor gekozen om Gulp te gebruiken. Om gulp te kunnen gebruiken moet je eerst een paar stappen doorlopen. 
Het is belangrijk dat de volgende packages in je package.json onder de devDependencies vallen:
`Gulp - NPM install --save-dev gulp`: om gebruik te maken van Gulp.

`Gulp-cli - NPM install --save-dev gulp-cli`: om gebruik te maken van Gulp in de command line interface.

`Gulp-clean-css - NPM install --save-dev gulp-clean-css`: om css te minifyen.

`Gulp-concat - NPM install --save-dev gulp-concat`: om alle css of alle js bestanden de bundlen.

`Gulp-uglify - NPM install --save-dev gulp-uglify`: om js te uglifyen.

Met gulp kan je in een gulpfile.js bestand je eigen code schrijven. Ik heb voor gulp gekozen omdat de site goede informatie bied en er veel tutorials op het internet over zijn die mij makkelijk op weg konden helpen.
In de gulpfile.js heb ik op de volgende manier de code geschreven om de css te minifyen en vervolgens te bundelen. Ik heb in het head.ejs bestand de bundle.css bestand gelinkt zodat ik dat niet in elk document hoef te doen. 

<img width="377" alt="Schermafbeelding 2022-04-10 om 14 37 57" src="https://user-images.githubusercontent.com/90198801/162618507-3216803a-6095-4c6b-8294-4d31c56d3380.png">

Je kan in de terminal `gulp bundleCss` typen om handmatig het css bestand te maken. Maar je kan ook in de terminal `gulp automatisch` neerzetten zodat je niet handmatig je CSS bestanden hoeft te minifyen en bundlen wanneer je eraan werkt.