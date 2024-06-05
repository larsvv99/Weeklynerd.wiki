# Bramus - Cross-document view transitions for mpas are here
@bramus@front-end.social / www.bram.us

## View transitions for single page transitions

Supported by chrome, not firefox and Safari not yet

document.addEventListener("click", e => {
if (!document.startViewTransition){

}

Met document.startViewTransition(() => {
nextSentence()
});

Wordt er een screenshot gemaakt van het huidige scherm, nadat de functie is uitgevoerd wordt uiteindelijk een nieuwe screenshot gemaakt van het nieuwe beeld. Uiteindelijk wordt het geanimeerd van het oude beeld naar het nieuwe beeld.

Voeg wel een fallback toe in je code voor het geval dat mensen een computer gebruiken waar view transitions niet op ondersteund worden.

:root{
view-transition-name: root;
}

### lagen
::view-transition bestaat uit meerdere lagen waaronder 

::view-transition
::view-transition-group(root)
  ::view-transition-image-pair(root)
  ::view-transition-old(root)
  ::view-transition-new(root)


::view-transition-old(*){
}

::view-transition-new(*){
}

Je kan keyframes toevoegen aan de view-transition aan de hand van een animatie. 

Daarnaast kan je ook op elementen een view-transition zetten zoals een box.

.box{
view-transition-name: box;
}

View transitions zijn nog niet helemaal optimaal want wanneer je te snel veranderd van pagetransition wordt de vorige animatie afgebroken waardoor de view transition minder soepel verloopt.

Je kan ook een transition maken tussen twee verschillende elementen zolang de naam maar hetzelfde is. Dus die moet je dan ook bij beide CSS benoemen.

Als je voor meerdere elementen wilt gebruiken kan je de view-transition-class: box; gebruiken alleen moet je nog steeds voor iedere element een eigen naam toevoegen, uiteindelijk wordt dat misschien gedaan door een auto waarde, maar dat is voor nu nog niet beschikbaar.

## View transitions voor multi-page application.
Dit werkt alleen in chrome

### Er zijn twee voorwaarden
De origin van de sites moet gelijk zijn.
Zo kan je wel van hallo.nl naar hallo.nl/login gaan maar niet van hallo.nl naar login.hallo.nl gaan.

### Pagereveal en pageswap
Ook heb je twee verschillende manieren van het gebruiken van deze multi page transitions: pageswap event en pagereveal event. 

# Miriam Suzanne - CSS Containers. What doe they know?

## Infinite loops door extrinsic en intrinsic sizing.

Containers kunnen alleen de grootte lezen van hun bovenliggende container.

state queries komen er misschien ook aan hiermee kun je de status van een container gebruiken.






