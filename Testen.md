## Tussentijdse feedback

### Vragen

- Wie is de eindgebruiker? Wat als aanwezigheid op een groot scherm wordt getoond zonder input mogelijkheid. Is inklokken dan ook nodig?

    Werkgevers, inklokken is nodig.

- Is het mogelijk om clockin/out entries te verwijderen. Delete → Method not allowed in Insomnia. Al geprobeerd via [werktijden.nl](http://werktijden.nl) uren overzicht, mogelijk ligt het aan onjuist gebruik `Date()` functie javascript?

    Geen delete.

- Wat is het benodigde format voor de start en end parameter voor het POSTen van clockin/out.

    Date-fns library. ISO

- Laatst ingeklokte tijd weergeven per medewerker, rest onder dropdown.
- Tijdsnotatie ingeklokte medewerkers - Datum.

## Accessibility

<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/c34e9b7b-ae53-4ae2-ae50-14fdeeecc643">

Door deze test ben ik erachter gekomen dat er een aantal form elements geen label hebben. Dit komt door de switch view knop. Deze is gemaakt met een checkbox en een aantal labels. Voor nu los ik dit niet op, omdat dit onderdeel is van de “hacky” oplossing van de switch view buttons.

## HTML Validator


<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/41d547d2-2573-4ffc-af84-4e84d78146b7">

Ook hier zitten errors tussen die ik niet ga oplossen, omdat deze behoren tot de switch view button.

## PageSpeed Insights


<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/1da83a94-4a24-414d-9e3a-6b1a9e4f11ca">

Met PageSpeed Insights heb ik geen problemen gevonden op de website los van langere laadtijden door het inladen van het script voor de inklok map.

## Device test


Ik heb de website getest op mijn pc, macbook, iPad en telefoon. Op geen van deze apparaten heb ik problemen ondervonden met het gebruiken van de website.

<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/4437c087-e658-479a-868a-2001633cf530">

<img height="400" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/e76e7a53-b3b7-4cb3-b932-d2bea0b3ec07">