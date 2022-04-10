# Gulp
Het minifyen van code doe je zodat het laden van een site minder lang duurt. Je maakt de code korter door onnodige regels en spaties uit de code te halen. Er zijn verschillende Minify(uglify voor JS) tools die je kan gebruiken. Een paar voorbeelden van populaire tools zijn Grunt, Gulp, Parcel en Babel. Ook zou je een website kunnen gebruik genaamd minifier.org, [Kijk hier](https://www.minifier.org). Op deze site kan je jouw CSS of JS code plakken en dan wordt het automatisch verkleind. 

Zelf heb ik ervoor gekozen om Gulp te gebruiken. Om gulp te kunnen gebruiken moet je eerst een paar stappen doorlopen. 
Het is belangrijk dat de volgende packages in je package.json onder de devDependencies vallen:
> Gulp - NPM install --save-dev gulp: om gebruik te maken van Gulp.

> Gulp-cli - NPM install --save-dev gulp-cli: om gebruik te maken van Gulp in de command line interface.

> Gulp-clean-css - NPM install --save-dev gulp-clean-css: om css te minifyen.

> Gulp-concat - NPM install --save-dev gulp-concat: om alle css of alle js bestanden de bundlen.

> Gulp-uglify - NPM install --save-dev gulp-uglify: om js te uglifyen.

Met gulp kan je in een gulpfile.js bestand je eigen code schrijven. Ik heb voor gulp gekozen omdat de site goede informatie bied en er veel tutorials op het internet over zijn die mij makkelijk op weg konden helpen.
In de gulpfile.js heb ik op de volgende manier de code geschreven om de css te minifyen en vervolgens te bundelen. Dit gaat op dezelfde manier met de javascript bestanden. De gebundelde bestanden geven wij aan in layout.ejs waardoor we niet in elk bestand apart de css of javascript file moeten linken.

<img width="359" alt="Schermafbeelding 2022-04-02 om 14 43 30" src="https://user-images.githubusercontent.com/90198801/161383882-29501459-84e7-4349-b4f1-2fb15dc7baa8.png">

Wanneer je in een css of js bestand aan het werk ben kan je de CSS automatisch bij laten werken in het gebundelde bestand door in de terminal: gulp automatisch neer te zetten. Voor JS zet je gulp automatischJs neer.