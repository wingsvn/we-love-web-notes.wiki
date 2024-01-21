
***
19.01.2023 toegankelijkheid met Fenna de Wilde

Fenna (oud-cmd'r) en haar team hebben een aantal awards gekregen voor beste website van het jaar o.a. vanwege mooie animaties die ze op hun websites hebben gebruikt. Websites met coole animaties zien er tof uit, maar zijn soms minder toegankelijk.

Hoe zorgen we ervoor dat een website toegankelijk is voor iedereen? We kunnen het volgende toepassen tijdens het coderen van een website:
>  focusstate voor keyboard gebruikers, niet iedereen gebruikt namelijk een muis of touch input.
   * :focus-visible
>  aria attributen voor aanvullende informatie over de functionaliteit van elementen
   * aria-label
   * aria controls
   * aria live
   * aria atomica
> carrousels: de container moet een role-region en een aria-role descriptie: 'carrousel' of 'slide' hebben. 
   * geen list item elementen gebruiken vanwege onduidelijkheid of deze hidden zijn of niet
   * carrousel controls moeten in de role: 'group zitten
   * er moet een aria-label zijn die aangeeft waar de controls voor dienen
> focus modals: focus op elementen zodat de gebruiker weet waar die is bij het tabben
> toegankelijkheidstesten: WCAG
> alt teksten bij images

extra's
* skip-to-content button
* prefers-reduced-motion
* autoplay/video/caroussels op pauze kunnen zetten

voorbeeld van toegankelijke website
* moooi.com
