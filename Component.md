# Wat is een progressive enhancement?
"Progressieve verbetering is een ontwerpfilosofie die een basislijn van essentiële inhoud en functionaliteit biedt aan zoveel mogelijk gebruikers, terwijl de best mogelijke ervaring alleen wordt geleverd aan gebruikers van de modernste browsers die alle vereiste code kunnen uitvoeren.

Het woord progressief in progressieve verbetering betekent het creëren van een ontwerp dat een eenvoudigere maar nog steeds bruikbare ervaring biedt voor gebruikers van oudere browsers en apparaten met beperkte mogelijkheden, terwijl het tegelijkertijd een ontwerp is dat de gebruikerservaring verbetert naar een meer boeiende, volledig uitgeruste ervaring voor gebruikers van nieuwere browsers en apparaten met uitgebreidere mogelijkheden"(MDN contributors,2022).

***

# Mijn Implementaties
## Disabled button tijdens fetchen
Mijn progressive enhancement is voornamelijk de shuffle button die word disabled tijdens het fetchen. Dit is zodat je niet opnieuw kan klikken terwijl er al een foto wordt gefetcht op dat moment. De web API's die ik hiervoor heb gebruikt zal ik nu uitleggen:

### HTMLElement -> setAttribute and removeAttribute
"Een boolean waarde die aangeeft of het besturingselement is disabled, wat betekent dat er geen klikken worden geaccepteerd."

```js
const element = (element) => {
    return document.querySelector(element)
}

const deButton = element('button')

export function startLoading() {
    deButton.setAttribute("disabled", true)
    deButton.innerHTML = 'loading'
}

export function stopLoading() {
    deButton.removeAttribute("disabled")
    deButton.innerHTML = 'shuffle'
}
```
De code hierboven definieert de functies startLoading en stopLoading, die een knop uitschakelt en de tekst van de knop wijzigt. De knop die wordt bediend, wordt geselecteerd met behulp van de element-functie, die een element in de DOM selecteert op basis van een opgegeven argument (in dit geval 'button').

StartLoading zorgt ervoor dat de knop wordt **disabled** en verandert de tekst in "loading". Dit geeft aan dat er een proces aan de gang is en voorkomt dat de gebruiker herhaaldelijk op de knop klikt terwijl het proces nog bezig is.

stopLoading schakelt de knop weer in, **enabled**, en verandert de tekst terug naar "shuffle". Hiermee geef ik aan dat het proces is voltooid en dat de knop weer klaar is voor gebruik.

Het gebruik van **setAttribute("disabled", true)** en **removeAttribute("disabled")** stelt je in staat om de status van de knop te beheren, terwijl innerHTML wordt gebruikt om de tekst binnen de knop te wijzigen en visuele feedback te geven aan de gebruiker.

***

### setTimeout
"De globale methode setTimeout() stelt een timer in die een functie of gespecificeerd stuk code uitvoert zodra de timer afloopt."

```js
const fetchRandomCatImage = () => {
  fetch(url)
    .then(response => response.json())
    .then(data => {
      const imageUrl = 'https://cataas.com' + data.url;
      const img = document.createElement('img');
      img.src = imageUrl;
      const container = document.getElementById('cat-container');
      container.innerHTML = '';
      container.appendChild(img);
      setTimeout(() => {
        stopLoading();
        fetchRandomCatImage();
      }, 1000);
    })
    .catch(error => {
      console.log('Error:', error);
      const container = document.getElementById('cat-container');
      container.innerHTML = 'Error occurred while fetching cat image.';
    });
};
```
De functie fetchRandomCatImage, is verantwoordelijk voor het ophalen van random katten afbeelding. 

Daarna wordt een timeout van 1 seconde (1000 milliseconden) ingesteld met behulp van **setTimeout**. Binnen deze timeout wordt de functie stopLoading aangeroepen om de loadingstate te stoppen. Vervolgens wordt de functie fetchRandomCatImage opnieuw aangeroepen binnen de timeout. Hierdoor wordt na een timeOut van 1 seconde een nieuwe random katten afbeelding opgehaald.

***

## Checken of je internet hebt
Het is belangrijk om feedback te weten of de gebruiker online is om een optimale ervaring te hebben. Hiervoor heb ik **navigator.online** gebruikt om een message te displayen als iemand geen internet heeft.

![online](https://github.com/Hilal-Tapan/front-end-A1/blob/main/images/offline.png)

### navigator.onLine
Checken of je offline bent en een message displayen.

```js
deButton.addEventListener("click", () => {
  console.log("klik");
  if (navigator.onLine) {
    fetchData();
    startLoading();
  } else {
    displayOfflineMessage();
  }
});
```

De code hierboven voegt een eventlistener toe aan de deButton. Wanneer er op de knop wordt geklikt, wordt de eventlistener geactiveerd. Binnen de eventlistener wordt gecontroleerd of de gebruiker online is met behulp van **navigator.onLine**. Als de gebruiker online is, wordt de functie fetchData aangeroepen en vervolgens wordt de functie startLoading aangeroepen om een loadingstate weer te geven terwijl de data wordt gefetched. Als de gebruiker offline is, wordt de functie displayOfflineMessage aangeroepen waar een bericht word getoond zoals in de code hieronder.

```js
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

***

## Hash change
"**De HashChangeEvent-interface** vertegenwoordigt gebeurtenissen die worden geactiveerd wanneer de fragment-ID van de URL is gewijzigd.
De fragment-ID is het deel van de URL dat volgt op (en het #-symbool bevat)."
Ik heb gebruik gemaakt van een hash change omdat ik als herkanser maar 1 module hoefde uit te werken van blok tech. Hiervoor leek het me handig om een single page application (SPA) te maken. Door het gebruik van hashchange-event kunnen specifieke acties of functionaliteiten worden uitgevoerd wanneer de ankerwaarde verandert. Hierdoor kan de inhoud van de pagina dynamisch worden bijgewerkt zonder de hele pagina opnieuw te laden.

### HashChangeEvent 
```js
export function router() {
    // Define the section where you want to display the content.

    // If there is no hash present in the URL, use the hash 'home'.
    if (window.location.hash === "") {
        window.location.hash = "home";
    }

    // Listen for changes in the URL hash and update the section content.
    window.addEventListener('hashchange', function () {
        const hash = window.location.hash;

        // Select the DOM elements that contain the content of different sections.
        var homeSection = document.querySelector('#home');
        var aboutSection = document.querySelector('#about');

        console.log('hash has changed', hash);

        // Remove the active class from the previous active section.
        const active = document.querySelector('.active');
        if (active) {
            active.classList.remove('active');
        }

        // Select the appropriate section and add the 'active' class.
        switch (hash) {

            case "#home":
                homeSection.classList.add('active'); // Adds the class
                console.log(active);
                break;

            case "#about":
                aboutSection.classList.add('active'); // Adds the class
                console.log(active);
                break;
        }
    }, false);
}
```

***

### Window.location & Window.addEventListener
**Window.location** =
Krijgt/stelt de locatie, of huidige URL, van het windowObject in.

**Window.addEventListener** = 
Registreert een eventHandler voor een specifiek eventType in het venster.

***

## Conclusie
Voor dit project heb ik dus gebruik gemaakt van de volgende web API's:
* HTMLElement -> setAttribute and removeAttribute
* setTimeout
* navigator.onLine
* HashChangeEvent
* Window.location & Window.addEventListener


