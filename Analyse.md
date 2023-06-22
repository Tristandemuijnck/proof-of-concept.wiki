# Analyse

## 🗣️ Briefing

### Vragen vooraf

- Voor wie is deze website? Doelgroep?
- Welke diensten worden aangeboden?
- Welke content is er beschikbaar?
- Op welke devices moet de website beschikbaar zijn?
- Is er een huisstijl waar aan moet worden voldaan?
- Hoe krijgen we toegang tot de API?

## Debriefing

### Contactgegevens

- Werktijden.nl
- Rick Kort - Rick.kort@werktijden.nl
- David Withuis - David.withuis@werktijden.nl
- Keizersgracht 8, Amsterdam
- 088-0550550

### Achtergrondinformatie

Met [Werktijden.nl](http://werktijden.nl/) kan je eenvoudig roosters maken als werkgever. Zo is het mogelijk om een personeelsplanning op te stellen, verlofregistratie bij te houden en urenregistratie door te geven. Binnen enkele minuten is het rooster gereed en inzichtelijk voor collega's. 

Werktijden.nl functioneert als één centraal communicatiesysteem. Dit zorgt ervoor dat communicatie niet via verschillende platformen loopt. Ook functioneert het als telraam voor de accountantskantoren, alle uren zijn beschikbaar in een overzicht.

### Opdrachtomschrijving

[Werktijden.nl](http://werktijden.nl/) wil een aanwezigheidsbord webapp, waar gebruikers kunnen in- en uitklokken. Je kan als gebruiker in klokken en uit klokken. Zo zou je op het aanwezigheidsbord moeten kunnen zien wie er aan het werk zijn op dat moment. Ook kan je zien als er iemand verdwijnt van het scherm. Het is de bedoeling dat aanwezige en afwezige werknemers van elkaar gescheiden zijn. 

Om dit te bereiken hanteren wij de bijgeleverde styleguide en layout van werktijden.nl.

### Randvoorwaarden

- We maken gebruikt van GET en POST requests op de API.
- We werken met NodeJS, EJS en Express.
- We hebben allemaal een eigen API authorization token.
- Accessibility zo dicht mogelijk bij 100%, maar geen prioriteit.
- We werken aan de hand van de geleverde styleguide en layout.
- We werken individueel, om zo onze eigen ontwikkeling te kunnen bestuderen.

### Gebruikers van het eindresultaat

De website is bedoeld voor werkgevers om een overzichtelijke personeelsplanning te kunnen maken en om verlof aanvragen te kunnen beantwoorden. Uiteindelijk gebruiken werknemers de app ook, om uren in te vullen en verlof aan te vragen.

### Oplevering

De oplevering is op 22 juni 2023

# User story

Voor dit project heb ik de volgende user story gevormd:

> Als gebruiker wil ik een overzicht van de aanwezigheid zien, zodat ik kan zien wie er is in- en uit geklokt.
> 

> Als gebruiker wil ik kunnen in- en uitklokken, zodat ik mijn aanwezigheid kan registreren.
> 

# Project Planning

Voor dit project heb ik de volgende taken gemaakt:

<img width="600" alt="planning" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/aa27a499-3b9d-44c4-8147-d825f0068eee">

### Planning poker

Ik heb met behulp van planning poker de hoofdtaken verdeeld over kleinere taken. Hier heb ik een score bij gezet om aan te geven hoe lang ik er over denk te doen. 5 is hierbij een dagdeel.

<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/6a7a91cf-d032-425b-ab3b-4337d58111e8">

# DoD

- [x]  Er is een overzicht beschikbaar met alle aanwezige werknemers
- [x]  Er is een overzicht beschikbaar met alle afwezige werknemers
- [x]  Een werknemer kan inklokken
- [x]  Een werknemer kan uitklokken