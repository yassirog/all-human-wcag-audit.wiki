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

## Lighthouse geslaagde controles
* [aria-*]-kenmerken komen overeen met hun rollen
* [aria-hidden="true"] is niet aanwezig in het document <body>
* [role]-elementen bevatten alle vereiste [aria-*]-kenmerken
* Elementen met een ARIA [role] die vereisen dat onderliggende elementen een specifieke [role] bevatten, bevatten alle vereiste onderliggende elementen.
* [role]-waarden zijn geldig
* [aria-*]-kenmerken bevatten geldige waarden
* [aria-*]-kenmerken zijn geldig en niet verkeerd gespeld
* Knoppen hebben een toegankelijke naam
* ARIA-ID's zijn uniek
* Afbeeldingselementen bevatten [alt]-kenmerken
* Formulierelementen hebben bijbehorende labels
* [aria-hidden="true"]-elementen bevatten geen focusbare onderliggende elementen
* Elements with the role=text attribute do not have focusable descendents.
* De contrastverhouding van achtergrond- en voorgrondkleuren is voldoende
* Document bevat een <title>-element
* <html>-element bevat een [lang]-kenmerk
* <html>-element bevat een geldige waarde voor het [lang]-kenmerk
* Links hebben een herkenbare naam
* Geen element dat een [tabindex]-waarde heeft die groter is dan 0
* Kopelementen worden weergegeven in aflopende volgorde

## Handmatige test

* The page has a logical tab order
* Interactive controls are keyboard focusable
* User focus is not accidentally trapped in a region
* Custom controls have asssociated labels
* Visual order on the page follows DOM order
* Offscreen content is hidden from assistive technology

**Keyboard**

Het tabben door de website werkt gewoon goed, hij selecteert alle elementen alhoewel moet je door veel dingen tabben om ergens bij te komen.

**Screenreader**

* Images hebben geen alt tekst
* De volgorde van elementen zijn wel juist

**Interactive Elements**

De buttons worden duidelijk aangegeven waarop je kan klikken, je hebt ook lijsten van videos waar je op kan klikken, wat ook best wel duidelijk is maar minder goed dan de buttons.

**Headings and landmarks**

De website maakt geen gebruik van "main", "article" of "section". Ze gebruiken alleen div's en van hun eigen YouTube framework.

## Kleur Contrast

### **Check the contrast for all large-sized text.**

De kleur contrast (light theme) bij Youtube heeft als resultaat 16.3 voor de headers omdat ze een witte achtergrond gebruiken met zwarte tekst kleur wat zorgt voor een duidelijk contrast. De zwarte tekst slaagd voor alle levels.

### Check the contrast for all normal-sized text.

De zwarte tekst heeft weer resultaat 16.3 wat zorgt voor weer een duidelijke contrast. Ze hebben ook grijze text als normal-sized text die bijvoorbeeld een kanaalnaam, weergaven en de uploadtijd weergeeft en die scoort natuurlijk lager.

![image](https://github.com/yassirog/all-human-wcag-audit/assets/144006281/91b41628-e4f5-4e94-8e09-91d67d1d379c)

(Voorbeeld van grijze normal-sized text)

![image](https://github.com/yassirog/all-human-wcag-audit/assets/144006281/206294f3-a707-4f83-a367-3b657772204c)

(Voorbeeld van zwarte normal-sized text)

### **Check the contrast for all icons.**

De icons van Youtube zijn zwart met een witte achtergrond waardoor ze ook een score hebben van 16.3

![image](https://github.com/yassirog/all-human-wcag-audit/assets/144006281/05f5a301-8156-4b92-a0fe-b87263cb4a0b)

(Voorbeeld van youtube iconen)

### Check the contrast of borders for input elements (text input, radio buttons, checkboxes, etc.)
Youtube heeft alleen één zoekbar en die outline is grijs waardoor het niet al te goede contrast heeft en scoort hiervoor een 3.8

### Check text that overlaps images or video.
Youtube heeft geen tekst die foto's of video's overlappen. Tekst staat naast of onder een video of foto, nooit er doorheen of erop.