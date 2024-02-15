# Stop using JS for that

## The rule of least power

Choose the least powerful language suitable for a given purpose. 

HTML is de basis voor wat jij over probeert te brengen op de webpagina.

## Once you learn something
### you don't learn it again

Browsers die jij tig jaren geleden hebt gemaakt, maar dat betekend niet dat er niet veel veranderd is. Als je iets bouwt wat je al eerder hebt gebouwd bekijk dan of er een betere manier is om tot hetzelfde resultaat te komen.

## Custom toggles

`<label>
<input type="checkbox"/>
My awesome feature
</label>`

`input{
appearance: none;
}`

Hiermee kan je tegen de browser zeggen dat je niet de styling van de operating system wilt, maar deze zelf wilt schrijven.

`:checked {
background: green;
}`

`input: focus{
outline: none;
outline-color: transparant;
}
`
Dit hoef je niet meer te gebruiken


`
input:focus-visible{
outline: 2px solid dodgerblue;
outline-offset: 2px;
}
`

## Datalist

<input list="frameworks"/>
<datalist id="frameworks">
<option>optie1</option>
<option>optie2</option>
<option>optie3</option>
<option>optie4</option>
<option>optie5</option>
</datalist>

`<input type="color">`

`input{
color-scheme: dark;`

## In-page transitions
`html {
 scroll-behavior: smooth
}`

De browser doet hier al het werk voor je. Voorheen met jQuery moest dat de hele tijd worden berekend en als je computer dan te sloom was deed die het niet. De animatie ziet er met deze code eigenlijk altijd goed uit.

Dit is ook weer beschikbaar in JS
`behavior: smooth`

### Accessibility
Voor de mensen die gevoelig zijn voor beweging wil je dit uitzetten.

`@media
(
prefers-reduced-motion:
no-preference
) {html{
scroll-behavior: smooth;
}
}`

`#mytarget{
scroll-margin-top: 100px;}`

Om te zorgen dat je header niet boven een H-element komt bijvoorbeeld.

`#my-target:target{
outline: 10px solid deeppink;
transition: 1s eade-in-out outline;
}`

`div{
position:relative;
}`

`div>.sticky{
position: sticky;
top: 50%;
}`

Hierdoor beweegt een element mee totdat het punt wordt bereikt.

## Caroussels

`<div class="scroller">`

`<div class="option1"> 1 </div>`

`<div class="option2"> 2 </div>`

`<div class="option3"> 3 </div>`

`</div>`


`.scroller{
scroll-snap-type: x mandatory;
}`

`.scroller div{
scroll-snap-align: start;
}`

### Adam argyle oh snap!

## Accordions and models

`<details>`

`<summary> Here is my title </summary>`

`<p> Here is my paragraph </p>`

`</details>`

Handig om de summary een hover te geven om duidelijkheid te creëren dat er op geklikt kan worden.

## `<dialog>`

Heeft een klein beetje JS nodig om ze te tonen. Dialog is een nieuwe element in html.

## Container queries
Werken als media queries ipv hoe kijk breed is de browser, kijk je naar hoe breed is een component.

## Wat vond ik interessant?
Wat interessant voor mij was om te zien was dat sommige code die je heel complex kan maken veel simpeler opgelost kan worden. Ook de twee zinnen, "The rule of least power" en "Choose the least powerful language suitable for a given purpose" triggeren mij om een zo simpel en effectief mogelijke code te schrijven. Ook vind ik de suggestie voor het kijken van Adam Argyle - oh snap! top, deze wil ik dan ook in de toekomst gaan bekijken. Wat mij nog meer heel nieuwsgierig maakte was het aantal termen en opties die ik nog niet kende in HTML & CSS. Daarbij gezegd hebbende dingen die ik al weet kunnen ook veranderen, daarom moet ik ervoor zorgen dat ik bij blijf en opnieuw moet blijven leren.

## Wat ga ik meenemen?
* Proberen om "the least powerful language suitable for a given purpose" op mijn eigen code te betrekken.
* Het leren van meer HTML & CSS elementen om eventuele JS te voorkomen.
* Het vaker gebruiken en doorspitten van MDN om meer info in mij op te nemen.


