# Client-side Component
<!-- 
Explain how your client-side progressive enhancement works. 

* What client-side JavaScript are you using? Explain your code.
* What features of ES6 are you using? 
* What did you enhance with CSS?
* What is the fallback when JavaScript is not being used?
* How is browser support? Does the feature work in all browsers? -->

## mijn component: Slider
mijn slider component bestaat voor een grootste deel uit CSS. 
In de html heb ik afbeeldingen van de slider toegevoegds en heb ik de buttons onderin een ID gegeven zodat er snel van slider gewisseld van worden. Met CSS heb ik het scrollbaar gemaakt en het smooth laten overlopen. 

Met javascript heb ik 2 buttons toegevoegds om naar links en rechts te gaan. 

<img src="./images/slider.png" width="375px" alt="slider">

Wanneer ik de javascript uitzet, kan je nog steeds de slider gebruiken, alleen zullen de buttons aan de zijkanten het niet meer doen en zullen deze verdwijnen.
Wel kun je de buttons onder de slider blijven gebruiken. Dit omdat deze button werken met de id van elk image in de slider.

<img src="./images/slider_no_js.png" width="375px" alt="slider zonder javascript">

wanneer ik ook de CSS uitzet, komen afbeeldingen in de slider onderelkaar terecht. De afbeeldingen van de slider hebben dezelfde size omdat ik dit van te voren al verkleint heb zodat het zonder CSS het niet enorm groot op de pagina komt.

<img src="./images/slider_no_css.png" width="375px" alt="slider zonder javascript">

## locatie api's
Ik gebruik 2 locatie api's, de een om coordinaten op te halen in de client-side. De ander om de coordinaten om te zetten naar een stad/plaatsnaam in de server. Wanneer beide api's werken, word de plaatsnaam in de locatie input field weergegeven. Dit scheelt voor de gebruiker tijd, want dan hoeft die de plaatsnaam niet zelf in te vullen. 

<img src="./images/with_api.png" width="375px" alt="met api">

Wanneer javascript uitstaat in de browser, dan zal ook de web api in de client-side het ook niet meer doen. Waardoor de api in de server geen coordinaten krijgt en waardoor die het ook niet meer doet. De gebruiker merkt hier niks van. Wanneer javascript uit staat moet de gebruiker handmatig zijn/haar locatie invullen. 

<img src="./images/without_api.png" width="375px" alt="zonder api">

## ES6
Ik gebruik een aantal features van ES6. Ik gebruik de arrow function om mijn functies op te schrijven. Dit was eerst even wennen maar na een tijdje was het heel makkelijk. Verder maak ik gebruik van let en const. Let gebruik ik voor variabelen die ik later ga veranderen en const bij variabelen die ik niet wil en mag veranderen.