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

## ES6
Ik gebruik een aantal features van ES6. Ik gebruik de arrow function om mijn functies op te schrijven. Dit was eerst even wennen maar na een tijdje was het heel makkelijk. Verder maak ik gebruik van let en const. Let gebruik ik voor variabelen die ik later ga veranderen en const bij variabelen die ik niet wil en mag veranderen.