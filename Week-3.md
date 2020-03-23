# Templating engines

Ik heb onderzoek gedaan naar 3 verschillende template engines die ons aanbevolen werden: Pug, EJS en Handlebars. Hieronder laat ik in het kort mijn onderzoek zien, en de conclusie waarom ik mijn gekozen template engine gebruik.


## EJS
Op de website wordt in het kort uitgelegd wat EJS precies is en inhoud. Ze laten hier ook gelijk alle voordelen van EJS zien om je in het kort hierover te informeren.

![image](https://user-images.githubusercontent.com/59015908/77266702-83cc6880-6ca0-11ea-9cc9-a82d5f411ced.png)


EJS maakt gebruikt van de volgende tekens om aan te geven dat EJS gebruikt wordt: <% 'code' %>
![Screenshot 2020-03-19 at 23 51 14](https://user-images.githubusercontent.com/59015908/77121878-862e8880-6a3c-11ea-9131-1830609bc863.png)
Hiermee kan ik erg makkelijk de HTML en JS apart van elkaar houden en overzichtelijk bekijken zonder verward te raken. Dit is dus ook een ideale template engine om mee te beginnen te werken.

Het installeren is ook heel makkelijk door middel van:
```
$ npm install ejs
```

Bron: https://ejs.co/

## Handlebars
Handlebars is een simpele templating language.
Het gebruikt een template en een input object om HTML te genereren of andere text formats. 
Handlebars templates zien eruit als normale text met de Handlebars expressions.
Handlebars gebruikt de volgende expressions: {{ wat content, gevolgd door een }}.
![Screenshot 2020-03-19 at 23 47 11](https://user-images.githubusercontent.com/59015908/77121638-f5f04380-6a3b-11ea-8474-ef8b53eb8e5d.png)

De installatie van Handlebars vond ik erg verwarrend en ik snap ook niet precies wat ik moest doen. Er werden termen gebruikt waar ik nog niet bekend mee ben en dus ook niet weet wat ik precies moest doen.

![Screenshot 2020-03-23 at 01 01 31](https://user-images.githubusercontent.com/59015908/77267106-d6f2eb00-6ca1-11ea-82b7-9ae88161e9ec.png)

Er wordt bij Handlebars veel gebruik gemaakt van nesten. Ik vind ook dit erg verwarrend om te zien omdat ik zelf nog niet eens goed weet hoe de semantiek van Javascript in elkaar zit en het door dit nesten van Handlebar alleen maar verwarrender wordt.

Bron: https://handlebarsjs.com/guide/#what-is-handlebars

## Pug
Het algemene rendering process van Pug is simpel, pug.compile() compiled de Pug source code in een Javascript functie die een data object (genaamd "locals") als een argument neemt. Call die functie met je data en het zal een string van HTML met je gerenderde data teruggeven.
Pug gebruikt dus zijn eigen expression 'pug':
![Screenshot 2020-03-19 at 21 59 35](https://user-images.githubusercontent.com/59015908/77114511-eddcd780-6a2c-11ea-95ab-7432f5041434.png)
Hierdoor heb je amper door dat je een template engine gebruikt omdat het niet opvalt. Ik vind dit erg verwarrend omdat ik zelf nog niet zo goed met Javascript ben en hierdoor Pug en Javascript door elkaar zal halen. Pug kan later erg handig zijn als ik meer ervaren met Javascript ben.

Het installeren gaat dan wel weer heel makkelijk door middel van:
```
$ npm install pug
```

Bron: https://pugjs.org/api/getting-started.html

## Keuze
Ik heb de template engine EJS gekozen. Ik vind EJS erg overzichtelijk en het makkelijkste te leren en te begrijpen. Je kan het toevoegen in een normale HTML pagina en je kan heel duidelijk aangeven wanneer er gebruikt wordt gemaakt van EJS.

# Packages
### Body-parser
 
Body-parser extract the entire body portion of an incoming request stream and exposes it on req. body . The middleware was a part of Express.js earlier but now you have to install it separately. This body-parser module parses the JSON, buffer, string and URL encoded data submitted using HTTP POST request.

Installatie:
```
npm install body-parser
```
### Slug

Slugifies strings, even when they contain Unicode.
Make strings URL-safe. Hierdoor is elke URL toegangbaar en veilig. 
Dit is erg handig voor mijn project omdat ik hierdoor geen errors zal krijgen dat de URL's onveilig zijn of het niet doen.

Installatie:
```
npm install slug
```

### Dotenv

The dotenv is a zero-dependency module that loads environment variables from a . env file into process. env . Storing configuration in the environment separate from code is based on the Twelve-Factor App methodology

Een dotenv file heb je altijd nodig, in deze file zet je de volgende informatie voor jezelf neer:
```
DB_HOST=localhost
DB_PORT=3000
DB_NAME=mymdatabase
```

Installatie:
```
npm install dotenv
```

Bronnen: https://www.npmjs.com/package/dotenv https://www.npmjs.com/package/slug  https://www.npmjs.com/package/body-parser

# Front-end Development

- Een event is de communicatie tussen de DOM en de javascript.

- Bubbling = bobbelt omhoog naar het bovenste element, de window.

- Click => callback.

 - Var name = “pepijn”
   Name =”jan”
   jan overschrijft nu pepijn.

- Een object is een referentie naar een stukje in je geheugen.

- Function = once
  Once is een referentie
  (“click”, once);

- Closure zorgt dat hij buiten zijn eigen scope ook bij andere scopes variables kan vinden. 