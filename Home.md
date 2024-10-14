# Lighthouse Test
![image](https://github.com/user-attachments/assets/eaf91d14-fda8-4cf1-9a4a-bf9967e11444)

### Failed Audits
* Image elements do not have [alt] attributes
* Links do not have a discernible name
* Background and foreground colors do not have a sufficient contrast ratio.
* `<video>` elements contain a <track> element with [kind="captions"]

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
* [role] values are valid
* Document has a `<title>` element
* `<html>` element has a [lang] attribute
* `<html>` element has a valid value for its [lang] attribute
* Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`).
* List items (`<li>`) are contained within `<ul>`, `<ol>` or `<menu>` parent elements
* No element has a [tabindex] value greater than 0
* Touch targets have sufficient size and spacing.
* [lang] attributes have a valid value
* Heading elements appear in a sequentially-descending order
* Uses ARIA roles only on compatible elements
* Deprecated ARIA roles were not used
* Image elements do not have [alt] attributes that are redundant text.
