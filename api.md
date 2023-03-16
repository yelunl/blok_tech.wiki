# API's

Ik heb onderzoek gedaan naar verschillende soorten api’s door de lijst van MDN Web api’s te bekijken. Hieruit had ik een paar web Api’s gevonden die mij wel interessant leken om te gebruiken in mijn app. 1 daarvan is de [Geolocatie web api](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API). Hiermee kan je de coordinaten van iemands locatie te weten komen. Dit vond ik wel handig om te gebruiken aangezien gebruikers in een matching app elkaar uiteindelijk in de echte wereld gaan ontmoeten. Voor het gebruik van deze web api heb ik de documents gelezen op MDN en deze laten werken in de browser.

## Hoe werkt de web API?
De geolocate api werkt door eerst een call te maken naar navigator.geolocatie

`navigator.geolocatie`

Hierdoor vraagt de browser om toestemming te krijgen tot de locatie van het apparaat. 
Om uiteindelijk de locatie te vinden gebruik ik de getCurrentPosition. Deze neemt 2 argumenten. Een success callback en een error callback. Wanneer de gebruiker toestemming geeft dan zal de success callback worden uitgevoerd. Wanneer die weigert zijn locatie te geven, word de error callback uitgevoerd. 

`navigator.geolocatie.getCurrentPosition(succes, error);`

Succes neemt nog een parameter. Hierin zit de object met daarin informatie over de locatie. Die haal je eruit.

`const succes = (position) => {
    longitude = position.coords.longitude;
    latitude = position.coords.latitude;
}`

## Third-party API
De geolocatie haalt alleen de coordinaten op van iemands locatie. Dit is voor mensen niet heel leesbaar. Dus ben ik verder gaan zoeken om de coordinaten om te zetten naar een adres/plaats. Voor vele third-party API moet je betalen of zat er een limiet aan. Maar gelukkig heb ik een gratis versie gevonden van een API dat coordinaten omzet in een locatie. Dat heet blijkbaar reverse geolocation. Ik had eerste [Positiontack API](https://positionstack.com) gebruikt. Maar nadat ik het had geimplemeteerd, had ik gemerkt dat het erg langzaam werkte. Dus ben ik verder gaan kijken.
Ik heb uiteindelijk de API van [Locationiq](https://locationiq.com) gebruikt. Hiervoor moest ik een account aanmaken en een API key genereren. Doormiddel van de documentatie op hun website heb ik doormiddel van fetch de API werkend gekregen. 

## Hoe werkt het?
```const getLocation = async () => {
    try {
        const response = await fetch(`https://eu1.locationiq.com/v1/reverse?key=${apiKey}&lat=${latitude}&lon=${longitude}&format=json`);

        if (response.ok) {
            jsonResponse = await response.json();
            console.log(jsonResponse.address.city);
            locationInput.value = jsonResponse.address.city;
        }
        // throw new Error('request failed');
    } catch (err) {
        console.log(err);
    }
}
```

Ik gebruik fetch om de call te maken. Om de call te maken heeft de api mijn API key, longitude en latitude nodig. Wanneer het is gelukt kan ik met de response de plaatsnaam eruit halen. De plaatsnaam zet ik in de locatie input field.

## Problemen
Alle web en third-party APIs had ik in de client side gemaakt omdat de geolocatie web API de coordinaten genereert die nodig is voor de third-party API. Het nadeel daarvan is dat de API key zichtbaar word in de browser, wat niet goed is. Dus heb ik de third-party api verplaats naar de server.js. De third-party API heeft wel de coordinaten nodig die in de client-side worden gegenereerd. Hoe ik deze coordinaten moest sturen naar de server, was even puzzelen. Uiteindelijk heb ik de geolocatie een pagina eerder laten genereren en bij de volgende verzoek naar de server deze coordinaten laten meenemen in een hidden input field, zodat de third-party API erbij kan. En die zet het in de value van de locatie input field