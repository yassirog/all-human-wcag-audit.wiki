# WCAG Audit
Ik heb ervoor gekozen om Youtube te gebruiken als website om de toegankelijkheid te testen.

## Lighthouse Test
![image](https://github.com/yassirog/all-human-wcag-audit/assets/144006281/a5004f99-94e4-4c9b-baad-664d6355f8b2)

## Lighthouse Fouten
**[role]-elementen zijn niet opgenomen in het vereiste bovenliggende element**

Sommige onderliggende ARIA-rollen moeten opgenomen zijn in specifieke bovenliggende rollen om de beoogde toegankelijkheidsfuncties op de juiste manier uit te voeren.
![image](https://github.com/yassirog/all-human-wcag-audit/assets/144006281/97db4ea8-ffe4-4342-bc5b-8649b1def285)

**Elements with role="dialog" or role="alertdialog" do not have accessible names.**

ARIA dialog elements without accessible names may prevent screen readers users from discerning the purpose of these elements.
![image](https://github.com/yassirog/all-human-wcag-audit/assets/144006281/b9c5e0be-cc92-427e-aee0-d397c036e2bd)

**ARIA tooltip-elementen hebben geen toegankelijke namen.**

Als een tooltip-element geen toegankelijke naam heeft, kondigen schermlezers dit aan met een generieke naam, waardoor het veld onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

div#center > ytd-searchbox#search > button#search-icon-legacy > tp-yt-paper-tooltip.style-scope
<tp-yt-paper-tooltip prefix="" class="style-scope ytd-searchbox" role="tooltip" tabindex="-1">