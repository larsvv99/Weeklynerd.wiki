* Afgestudeerd bij CMD
* Is creative developer
* Werkt bij Noors tech bedrijf

## Toegankelijkheid
Toegankelijkheid is een van de belangrijkste dingen is al die animaties die eigenlijk alle aandacht trekken zijn heel leuk, maar als de toegankelijkheid niet goed is kunnen sommige mensen het niet gebruiken.

Programma's die ze gebruikt:
* Nextjs + type script
* Emotion CSS library
* Sanity
* Framer motion

Dingen die ze eigenlijk altijd doet:
### Focus state voor keyboard gebruikers

### Aria attributes

1. Aria-label: geeft een label of beschrijvende tekst voor elementen die geen zichtbaar label hebben. 

2. Aria-controls: attribuut wordt gebruikt om een bedieningselement te koppelen aan het element dat het controleert. Hierdoor kunnen screenreaders de de verbinding begrijpen en meer context bieden aan gebruikers.

3. Aria-expanded: attribuut geeft de status aan van een element dat kan worden uitgeklap en ingeklapt zoals een accordion, dropdown menu etc. Het schakelt tussen de twee states "true" en false".

4. Aria-live: attribuut maakt dynamische wijzigingen mogelijk zonder de hele pagina te herladen. Voor mensen die kunnen zien, zijn deze updates direct zichtbaar. Deze kent 3 waardes: off, polite en assertive.

5. Aria-atomic: deze gaat vaak gepaard met de aria-live.

### Toegankelijke carousels
Dit is een van de lastigste en vervelendste dingen om toegankelijk te maken.

1. Carousel container: moet een `role="region"` hebben of het semantische element section. Daarnaast moet het een `aria-roledescription="carousel `hebben en een `aria-labelledby` of `aria-label`. De screenreader output is nu: Security - carousel.

2. Carousel container slide: Vermijd het gebruik van li elements in slides.

3. Carousel controls: moet een role="group" hebben.

### Focus guards
Dit zorg ervoor dat gebruikers met een keyboard
`<dialog></dialog>`

### Kleurcontrast
Mensen met een visuele beperking moeten ook de tekst kunnen lezen, maar ook bijvoorbeeld met veel zonlicht. Hiervoor kan je Wai gebruiken iets dat de contrast niveau berekend, figma heeft ook een tool om te kijken hoe goed het contrast is. Ook in chrome devtools kun je het contrast bekijken. 

### Lettergroottes
Lettertype en met name het lettertype grootte is ook van belang hiervoor is het streven minimaal 16 px te gebruiken. Dit is vooral gunstig voor mensen met beperkt zicht.

### Lijnlengtes
Voor optimale leesbaarheid is een regelengte van 50 tot 75 tekens, inclusief spaties, ideaal. Dit voorkomt dat lezers verdwalen en maakt het comfortabel om van regel naar regel te gaan. Op groter schermen beperk je meestal de breedte van de regels.

Hiervoor kan je de css unit ch gebruiken deze unit is gedefinieerd als de breedte van het karakter 0 van het font.

### Alt tekst voor afbeeldingen
Dit is essentieel belang voor mensen die geen afbeeldingen kunnen zien. Houd de beschrijving nauwkeurig.

### Correcte semantiek
Door de juiste semantische HTML-elementen te gebruiken om je inhoud te structureren, help je niet alleen screen readers bij het begrijpen van de opbouw en betekenis van je inhoud maar verminder je ook de behoefte aan overmatige Aria-attributen.

### Wat kun je nog meer doen
1. Skip to content button
2. Prefers-reduced-motion
3. Alle autoplay videos/carousels moeten gepauzeerd kunnen worden
4. Zelf een screenreader gebruiken

## Wat vond ik interessant?
Het begin was voor mij moeilijk te volgen. Ik snap het nut van de aria-labels wel alleen heb ik nog geen idee hoe te implementeren of welke te gebruiken. Toegankelijkheid was het onderwerp van deze Weeklynerd maakt iets in mij los. Dat heb ik van het begin van deze opleiding al een keer gehad. Ik vind het belangrijk dat een site toegankelijk is voor iedereen. Sommige van deze regels zijn een beetje verwaterd sinds ik weer een tijd uit de code ben, maar ik wil ze graag weer gaan oppakken. Misschien is een standaard Trello afvink lijst hier wel een handig hulpmiddel bij.

## Wat ga ik meenemen?
* Een trellobord aanmaken wanneer ik een site begin met alle toegankelijkheid regels daarin zodat ik deze kan afvinken.
* Verdiepen in de Aria-labels het hoe het precies in zijn werk gaat.
* Toekomstige sites voor iedereen toegankelijk maken.
