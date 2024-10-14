# Lighthouse Test
![image](https://github.com/user-attachments/assets/eaf91d14-fda8-4cf1-9a4a-bf9967e11444)

### Failed Audits
* Image elements do not have [alt] attributes
  * De afbeeldingen hebben geen alternatieve tekst voor als de afbeelding niet kan worden ingeladen, of wanneer er gebruik wordt gemaakt van een screenreader.
* Links do not have a discernible name
  * Van twee linkjes op de pagina is het niet duidelijk waar ze heen leiden, omdat ze een afbeelding bevatten in plaats van tekst.
* Background and foreground colors do not have a sufficient contrast ratio.
  * Meerdere elementen hebben laag contrast, waardoor ze slecht leesbaar kunnen zijn.
* `<video>` elements contain a <track> element with [kind="captions"]
  * De video op de pagina heeft geen subtitels, waardoor deze compleet ontoegankelijk is voor mensen met doofheid of slechthorendheid, of mensen die geen geluid af kunnen spelen. 

### Passed Audits
* [aria-*] attributes match their roles
* [aria-hidden="true"] is not present on the document `<body>`
* [role]s have all required [aria-*] attributes
* Elements with an ARIA [role] that require children to contain a specific [role] have all required children.
* [role]s are contained by their required parent element
* [aria-*] attributes have valid values
* [aria-*] attributes are valid and not misspelled
* Buttons have an accessible name
* [user-scalable="no"] is not used in the `<meta name="viewport">` element and the [maximum-scale] attribute is not less than 5.
* ARIA attributes are used as specified for the element's role
* [aria-hidden="true"] elements do not contain focusable descendents
* Elements use only permitted ARIA attributes
  * Er zijn geen ARIA attributes gebruikt die niet bestaan, en er zijn geen spelfouten gemaakt in de ARIA attributes die worden gebruikt.
* [role] values are valid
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
