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

om te zorgen dat je header niet boven een H-element komt bijvoorbeeld.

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

## Wat ga ik hiermee doen?


