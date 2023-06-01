# Wat is een progressive enhancement?
"Progressieve verbetering is een ontwerpfilosofie die een basislijn van essentiële inhoud en functionaliteit biedt aan zoveel mogelijk gebruikers, terwijl de best mogelijke ervaring alleen wordt geleverd aan gebruikers van de modernste browsers die alle vereiste code kunnen uitvoeren.

Het woord progressief in progressieve verbetering betekent het creëren van een ontwerp dat een eenvoudigere maar nog steeds bruikbare ervaring biedt voor gebruikers van oudere browsers en apparaten met beperkte mogelijkheden, terwijl het tegelijkertijd een ontwerp is dat de gebruikerservaring verbetert naar een meer boeiende, volledig uitgeruste ervaring voor gebruikers van nieuwere browsers en apparaten met uitgebreidere mogelijkheden"(MDN contributors,2022).

# Mijn Implementaties
## Disabled button tijdens fetchen
Mijn progressive enhancement is voornamelijk de shuffle button die word disabled tijdens het fetchen. Dit is zodat je niet opnieuw kan klikken terwijl er al een foto wordt gefetcht op dat moment. De web API's die ik hiervoor heb gebruikt zal ik nu uitleggen:

### HTMLButtonElement.disabled 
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
Deze code definieert de functies startLoading en stopLoading, die een knop uitschakelt en de tekst van de knop wijzigt. De knop die wordt bediend, wordt geselecteerd met behulp van de element-functie, die een element in de DOM selecteert op basis van een opgegeven argument (in dit geval 'button').

### setTimeout
### HTMLElement -> setAttribute and removeAttribute

## Checken of je internet hebt
### navigator.onLine
Checken of je offline bent en een message displayen.

## Hash change
### Window.onload
### HashChangeEvent 

## No script tag
