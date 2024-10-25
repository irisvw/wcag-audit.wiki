[Op Dreef - Mijn basisschool](https://www.opdreef-nissewijs.nl/nl/)

## Lighthouse Test
![image](https://github.com/user-attachments/assets/eaf91d14-fda8-4cf1-9a4a-bf9967e11444)

### Failed Audits
* Image elements do not have [alt] attributes
  * Probleem: De afbeeldingen hebben geen alternatieve tekst voor als de afbeelding niet kan worden ingeladen, of wanneer er gebruik wordt gemaakt van een screenreader.
  * Oplossing: Voeg de [alt] attribute toe aan de image elementen. `<img alt="alternatieve tekst">`
* Links do not have a discernible name
  * Probleem: Van twee linkjes op de pagina is het niet duidelijk waar ze heen leiden, omdat ze een afbeelding bevatten in plaats van tekst.
  * Oplossing: Voeg een aria-label attribute toe aan de links. `<a aria-label="Home">` en `<a aria-label="Nissewijs">`
* Background and foreground colors do not have a sufficient contrast ratio.
  * Probleem: Meerdere elementen hebben laag contrast, waardoor ze slecht leesbaar kunnen zijn.
  * Oplossing: Gebruik een [contrast checker](https://coolors.co/contrast-checker/ffffff-f6af14) om het contrast te controleren, en gebruik eventueel een [contrast generator](https://www.learnui.design/tools/accessible-color-generator.html) om een beter passende kleur te kiezen.
* `<video>` elements contain a <track> element with [kind="captions"]
  * Probleem: De video op de pagina heeft geen subtitels, waardoor deze compleet ontoegankelijk is voor mensen met doofheid of slechthorendheid, of mensen die geen geluid af kunnen spelen.
  * Oplossing: Voeg een `<track>` element toe aan het `<video>` element, zoals

  `<video src="video.webm">`

    `<track kind="captions" src="captions.vtt" />`

  `</video>`


### Passed Audits
* [aria-*] attributes match their roles
  * Alle aria attributes zijn correct gebruikt.
* [aria-hidden="true"] is not present on the document `<body>`
  * De body is niet verstopt van assistive technologies.
* [role]s have all required [aria-*] attributes
  * Sommige aria roles hebben verplichte attributes. Deze zijn correct gebruikt, of er zijn geen aria roles gebruikt. 
* Elements with an ARIA [role] that require children to contain a specific [role] have all required children.
  * Sommige aria roles moeten child elementen bevatten met een bepaalde rol om geldig te zijn.
* [role]s are contained by their required parent element
  * Sommige aria rollen mogen alleen gebruikt worden als ze in een bepaald parent element staan.
* [aria-*] attributes have valid values
  * De ARIA attributen die zijn gebruikt hebben geldige waardes die kunnen worden geinterpreteerd door assistive technologies.
* [aria-*] attributes are valid and not misspelled
  * De ARIA attributen die zijn gebruikt hebben geldige waardes en geen spelfouten.
* Buttons have an accessible name
  * Buttons hebben of innerText die de button beschrijft, of een ARIA label die de button beschrijft.
* [user-scalable="no"] is not used in the `<meta name="viewport">` element and the [maximum-scale] attribute is not less than 5.
  * Inzoomen en uitzoomen wordt niet geblokkeerd voor de gebruiker, en de gebruiker kan minimaal 5x inzoomen. 
* ARIA attributes are used as specified for the element's role
  * De juiste ARIA attributes zijn gebruikt voor de ARIA rol. Een element met de checkbox rol moet bijvoorbeeld de aria-checked attribute bevatten.
* [aria-hidden="true"] elements do not contain focusable descendents
  * Elementen met het attribute aria-hidden="true" hebben geen child elementen die in focus kunnen worden gebracht. 
* Elements use only permitted ARIA attributes
  * Er zijn geen ARIA attributes gebruikt die niet bestaan, en er zijn geen spelfouten gemaakt in de ARIA attributes die worden gebruikt.
* [role] values are valid
  * Elk element met een role heeft daarvoor een correcte waarde.
* Document has a `<title>` element
  * De pagina heeft een `<title>` element in de `<head>`.
* `<html>` element has a [lang] attribute
  * Het `<html>` element bevat een [lang] attribute.
* `<html>` element has a valid value for its [lang] attribute
  * De [lang] attribute van het `<html>` element heeft een valide waarde, zoals `<html lang="nl">`
* Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`).
  * `<ol>` en `<ul>` elementen bevatten alleen `<li>` elementen en 'script-supported elementen' die niets bijdragen aan de inhoud of layout van de pagina.
* List items (`<li>`) are contained within `<ul>`, `<ol>` or `<menu>` parent elements
  * Er bestaan geen `<li>` elementen die niet in een `<ul>`, `<ol>` of `<menu>` element staan. 
* No element has a [tabindex] value greater than 0
  * Geen enkel element heeft een tabindex attribute met een waarde groter dan 0. Dit beinvloed de navigatievolgorde en kan verwarrend zijn voor gebruikers.
* Touch targets have sufficient size and spacing.
  * Alle elementen die bedoeld zijn om aan te raken, zijn minstens 24 bij 24 pixels groot.
* [lang] attributes have a valid value
  * Alle [lang] attributen hebben een waarde die overeenkomt met een ISO-code voor een taal.
* Heading elements appear in a sequentially-descending order
  * Headings die lager in de rangorde zijn (zoals `<h4>`), komen niet voor headings die hoger in de rangorde zijn (zoals `<h1>`).
* Uses ARIA roles only on compatible elements
  * Er worden geen aria rollen toegewezen aan elementen die daarmee niet compatibel zijn.
* Deprecated ARIA roles were not used
  * Er worden geen ARIA roles gebruikt die verouderd zijn en niet meer gebruikt mogen worden.
* Image elements do not have [alt] attributes that are redundant text.
  * Afbeeldingen hebben geen alt tekst die precies overeenkomen met tekst die al bij de afbeelding staan, zodat dit niet dubbel wordt voorgelezen door een screen reader.

## Handmatige tests
### Keyboard
- De 'volgende' en 'vorige' knoppen hebben de stijl :focus { outline:none; }, waardoor het onduidelijk is welk element wordt gefocust.
- De indicator van welke foto de slideshow op zit, is focusable. Daarmee interacten is zinloos, omdat die selecteren naar de huidig actieve foto leidt. Degene die naar andere foto's leiden, hebben juist een tabIndex van -1 waardoor ze niet gefocust kunnen worden.
- De dropdown menus openen niet als ze worden gefocust op wijdere schermen.
- Op smallere schermen dienen de dropdowns geopent te worden met een '+' button. De button is een span en kan niet gefocust worden, waardoor ook op smallere schermen de dropdown niet geopent kan worden.

### Screen Reader
- Geen van de afbeeldingen hebben alt tekst en worden voorgelezen als 'unlabeled graphic'.
- De search button heeft geen label en wordt daarom voorgelezen als 'button'.
- De 'next' en 'previous' button hebben zowel een aria-label met respectief 'next' en 'previous', maar hebben ook tekst in het element staan met respectief 'next' en 'previous', waardoor het wordt voorgelezen als 'next button next' en 'previous button previous'.
- Elke keer als de carousel naar het eerste plaatje verschuift, wordt voorgelezen: '1 of 4 tab item'.
- De knopjes bij de carousel worden voorgelezen, ondanks dat mensen met screen readers daar zeer waarschijnlijk niets aan hebben. 
- Nadat ik bij de `<h2>` Welkom bij Basisschool Dreef aankom, kan ik niet meer verder omlaag navigeren. Om verder te komen moet ik naar de volgende heading springen, waardoor sommige content niet accessible is.
- Er wordt een `<hr>` element. Wordt voorgelezen als 'separator'. Onnodig en vervelend.
- De `<h3>` elementen in de tegels onderin de pagina worden allemaal in één keer voorgelezen.
- Er worden soms onnodig headings gebruikt, waardoor het lastig is om door de headings te navigeren.
- Als de cookie instellingen link wordt geklikt, wordt een pop-up window geopend, maar verschuift de focus van de screen reader daar niet heen. Je moet eerst de rest van de pagina doornavigeren voordat de reader naar de pop-up window gaat.

### Interactive elements
- De search button heeft geen label of beschrijvende tekst.
- Van veel links is het niet duidelijk dat het een link is voor gebruikers zonder muis (en dus geen :hover).

### Headings & Landmarks
- Er worden vaak onnodige headings gebruikt: de `<h3>` elementen voor 'Veiligheid', 'Samen', 'Ontmoeting', en 'Ontwikkeling'. Er hoort geen content bij. Ze zijn niet interactable.
- Er worden `<h3>`s gebruikt voor de links in de tegels onderaan de pagina. 