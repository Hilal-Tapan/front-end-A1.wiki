# Wat is een API?
Een API (Application Programming Interface) stelt programma's in staat om met elkaar te praten, gegevens uit te wisselen en taken uit te voeren. Een API definieert de regels en protocollen waarmee verschillende programma's met elkaar kunnen samenwerken. Het maakt het gemakkelijker voor ontwikkelaars om functionaliteit van andere programma's te gebruiken zonder de interne complexiteit te begrijpen.

Een API kan worden gezien als een verzameling instructies waarmee ontwikkelaars toegang kunnen krijgen tot bepaalde functies of gegevens van een ander programma. Het maakt de interactie tussen verschillende softwarecomponenten mogelijk en maakt het gemakkelijker om nieuwe toepassingen te bouwen door bestaande functionaliteit opnieuw te gebruiken.

## Wat is een Third party API?
Een third-party API is een manier waarop softwareprogramma's met elkaar kunnen communiceren en informatie kunnen uitwisselen. Stel je voor dat je een app hebt die weersinformatie wil tonen. In plaats van zelf alle weergegevens te verzamelen, kan de app gebruikmaken van een third-party API voor weergegevens.

Een API (Application Programming Interface) is als een set regels en protocollen die bepalen hoe verschillende softwaretoepassingen met elkaar kunnen praten en gegevens kunnen delen. Een third-party API is simpelweg een API die is ontwikkeld door een andere organisatie of partij dan de maker van de app.

Met een third-party API kan de app bijvoorbeeld weergegevens opvragen, zoals de temperatuur, voorspellingen of neerslaginformatie, zonder zelf een volledig weersysteem te hoeven bouwen. De app maakt verbinding met de API van een weerdienst en vraagt specifieke gegevens op die nodig zijn om de weergegevens weer te geven in de app.

## Wat is een web API?
Een web API fungeert als een interface tussen verschillende systemen, waarbij het ene systeem kan communiceren met het andere door HTTP (Hypertext Transfer Protocol) te gebruiken. De API specificeert de manier waarop verzoeken moeten worden gestructureerd en welke reacties kunnen worden verwacht. 

Web API's worden vaak gebruikt voor het uitwisselen van gegevens en het uitvoeren van bepaalde functies tussen verschillende applicaties, ongeacht het platform of de programmeertaal die wordt gebruikt. Ze worden veel gebruikt in webontwikkeling, mobiele app-ontwikkeling en integratie van softwaretoepassingen.

***

# Mijn Third Party API
**Cataas** is een openbare API die is ontworpen om willekeurige afbeeldingen van katten te genereren. Het is een leuke en speelse API waarmee je snel toegang kunnen krijgen tot katten afbeeldingen.

Met de Cataas API kun je verschillende verzoeken doen om katten afbeeldingen op te halen. Hier zijn enkele voorbeelden van de beschikbare endpoints:

/cat: Dit endpoint geeft een willekeurige afbeelding van een kat terug. Elke keer dat je dit endpoint aanroept, krijg je een andere kat te zien.

/cat/gif: Dit endpoint geeft een willekeurige geanimeerde GIF van een kat terug. Het is vergelijkbaar met het /cat-endpoint, maar met bewegende beelden.

/cat/says/{text}: Met dit endpoint kun je een tekst opgeven dat de kat 'zegt'. Het genereert een afbeelding van een kat met de opgegeven tekst erop.

/cat/cute: Dit endpoint geeft een willekeurige afbeelding terug van een schattige kat.

Het Cataas-project is vooral bedoeld als een leuke en creatieve manier om kattenafbeeldingen op te halen. Het heeft geen specifieke praktische toepassingen, maar kan worden gebruikt om wat vrolijkheid toe te voegen aan projecten of om te experimenteren met het ophalen van afbeeldingen via een API.

## Code
``` js
// Importeer functies uit andere JavaScript-bestanden
import { stopLoading, startLoading } from './states.js'

// Function to find elements in the html
const element = (element) => {
    return document.querySelector(element)
}

const deButton = element('button')


// Button to click for random data
// Adds an event listener to the button to retrieve new data
deButton.addEventListener("click", () => {
  console.log("klik");
  if (navigator.onLine) {
      fetchData();
      // show a loading state while data is being fetched
      startLoading();
  } else {
      displayOfflineMessage();
  }
});

export const fetchData = () => {
    const url = 'https://cataas.com/cat?json=true';
  
    // Function to fetch a random cat image
    const fetchRandomCatImage = () => {
      fetch(url)
        .then(response => response.json())
        .then(data => {
          // Retrieve the URL of the random cat image
          const imageUrl = 'https://cataas.com' + data.url;
  
          // Create an image element
          const img = document.createElement('img');
          img.src = imageUrl;
  
          // Append the image element to a container on your page
          const container = document.getElementById('cat-container');
          container.innerHTML = '';
          container.appendChild(img);
  
          // Set a new timeout to fetch the next random cat image
          // setTimeout(fetchRandomCatImage, 1000);
          // Loading state + progressive enhancement
          // Wait a second
            setTimeout(() => {
                stopLoading();

                // change data
                // VRAAG: waarom wordt de delay niet op de fetch toegepast maar wel op de button?
                fetchRandomCatImage
            }, 1000);


        })
        .catch(error => {
          console.log('Error:', error);
          
  
          // Show error message or perform error handling
          // For example, you can display an error image or show an error message in the container
          const container = document.getElementById('cat-container');
          container.innerHTML = 'Error occurred while fetching cat image.';
        });
    };
  
    // Call the function to fetch the first random cat image
    fetchRandomCatImage();
  };
  

  // Function to display an offline message
const displayOfflineMessage = () => {
  const offlineMessage = 'You are currently offline. Please check your internet connection and try again.';
  // Display the offline message in a container on your page
  const container = document.getElementById('cat-container');
  container.innerHTML = offlineMessage;
};

// Check online status on page load
if (!navigator.onLine) {
  displayOfflineMessage();
}
```

## Fallback
Als fallback die ik heb voor als javaScript niet werkt of uitstaat, is een noScript tag.

Een <noscript>-tag is een HTML-element dat wordt gebruikt om inhoud weer te geven voor gebruikers die JavaScript hebben uitgeschakeld in hun webbrowser.

Wanneer een webpagina wordt geladen, wordt normaal gesproken de JavaScript-code uitgevoerd om dynamische elementen en functionaliteit toe te voegen. Als JavaScript echter is uitgeschakeld in de browserinstellingen van een gebruiker, worden de JavaScript-gebaseerde functies niet correct weergegeven of uitgevoerd.

Met de <noscript>-tag kun je alternatieve inhoud aanbieden voor gebruikers zonder JavaScript. Binnen de <noscript>-tag kun je HTML-code plaatsen die wordt weergegeven wanneer JavaScript is uitgeschakeld. Dit kan nuttig zijn om ervoor te zorgen dat de basisfunctionaliteit van je website beschikbaar blijft voor gebruikers die geen JavaScript ondersteunen.

![noscript](https://github.com/Hilal-Tapan/front-end-A1/blob/main/images/no-js.png)

Zoals te zien is op de afbeelding heb ik in deze tag een tekst en een katten img geplaatst, dat als ze meer katten foto's willen ze javascript aan moeten zetten.


