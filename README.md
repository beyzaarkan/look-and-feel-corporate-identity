# HvanA – Opinie

Een responsive opiniepagina voor HvanA, ontworpen en ontwikkeld op basis van de bestaande huisstijl en onze gezamenlijke styleguide.

## Beschrijving

Voor deze opdracht heb ik de opiniepagina van HvanA nagemaakt. Hierbij heb ik rekening gehouden met de kleuren, typografie en visuele identiteit van HvanA.

De website bevat een uitgelicht artikel, verschillende opinieartikelen, een nieuwsbrief, dark mode, een mobiel navigatiemenu en de mogelijkheid om artikelen te markeren met een hartje.

De website is mobile first ontwikkeld en getest op toegankelijkheid met Lighthouse en aanvullende handmatige tests.

<!-- Voeg hier een screenshot van de website toe -->

🌐 [Bekijk de live website](https://beyzaarkan.github.io/look-and-feel-corporate-identity/)

## Kenmerken

### HTML

- Semantische HTML-elementen zoals `header`, `nav`, `main`, `section`, `article` en `footer`.
- Een logische headingstructuur.
- Alt-teksten bij afbeeldingen.
- Labels bij invoervelden en ARIA-attributen voor toegankelijkheid.

### CSS

- Gezamenlijke styleguide voor een consistente huisstijl.
- CSS custom properties voor kleuren.
- Flexbox en CSS Grid voor de layout.
- Mobile first met breakpoints op 600px en 800px.
- CSS nesting met de `&`-selector.
- Flexibele lettergroottes met `clamp()`.
- Dark mode met de `:has()`-selector.
- Interactieve hartjes met `:checked`.
- Zichtbare focusstates met `:focus-visible` en `:focus-within`.

### JavaScript

JavaScript wordt gebruikt om het mobiele navigatiemenu te openen en te sluiten. Hierbij worden `aria-expanded`, `aria-label` en `hidden` dynamisch aangepast.

## Toegankelijkheid

Ik heb de website getest met Lighthouse, toetsenbordnavigatie, VoiceOver en aanvullende handmatige toegankelijkheidstests.

- Lighthouse light mode: 100% accessibility-score.
- Lighthouse dark mode: 23/23 automatische controles geslaagd.
- Toetsenbordnavigatie en focusstates.
- Screenreader.
- Interactieve elementen.
- Headings en landmarks.
- Responsive weergave bij 320px en 200% zoom.

De testresultaten en verbeteringen zijn gedocumenteerd in issue #16.

## Bronnen

- [HvanA](https://hvana.nl/)
- [Gezamenlijke styleguide](https://m1riale.github.io/look-and-feel-styleguide/styleguide.css)
- [MDN Web Docs](https://developer.mozilla.org/)
- [The A11Y Project – Checklist](https://www.a11yproject.com/checklist/)
- [Google Fonts](https://fonts.google.com/)

## Licentie

This project is licensed under the terms of the [MIT license](./LICENSE).
