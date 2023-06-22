# Setup

De bouwfase van dit project is begonnen met het opzetten van het project. Hier maak ik gebruik van de volgende commands:

- `npm init`
- `npm install express ejs nodemon dotenv`

Vervolgens heb ik de basis code in de server.js file gezet. Hieronder valt het importeren van benodigde functies uit packages, het instellen van de server en het opzetten van een index get.

```jsx
import express from "express"
import * as dotenv from "dotenv"
```

```jsx
const server = express()

server.set("view engine", "ejs")
server.set("views", "./views")
server.set("port", process.env.PORT || 8000)
server.use(express.static('public'))

server.listen(server.get("port"), () => {
	console.log(`Application started on http://localhost:${server.get("port")}`)
})
```

```jsx
server.get("/", async (req, res) => {
	res.render("index")
})
```

Daarnaast heb ik de mappenstructuur opgezet met daarin:

- **Public** folder voor *assets, scripts* & *styles*.
- **Views** folder voor alles wat te maken heeft met pages.
- **.gitignore** file om ervoor te zorgen dat de een aantal files en folders niet mee worden gestuurd met een commit, zoals de *node_modules* folder.

# API Connection



Ik ben begonnen met het opzetten van de API connection. Hier maak ik gebruik van een API token die ik heb gegenereerd met mijn [werktijden.nl](http://werktijden.nl) test account. Ik maak een `async` function aan voor het fetchen van data. Hier voeg ik een aantal options aan toe, zoals `headers` met daarin de `Authorization` key.

```jsx
const options = {
	method: "GET",
	headers: {
		Authorization: `Bearer ${process.env.API_KEY}`,
	}
}
```

```jsx
async function dataFetch(url) {
	const data = await fetch(url, options)
		.then((response) => response.json())
		.catch((error) => error);
	return data;
}
```

Vervolgens maak ik gebruik van de `dataFetch` functie binnen de index GET route. Dit zorgt ervoor dat ik data kan doorsturen naar de index.ejs file.

```jsx
server.get("/", async (req, res) => {
	const info = await dataFetch("https://api.werktijden.nl/2/employees")
	res.render("index", {info})
})
```

# Aanwezigheidsoverzicht



Nu ik verbinding heb kunnen maken met de API ga ik aan de slag met het aanwezigheidsoverzicht. Hier kan een werkgever kijken wie er in- en uitgeklokt zijn.

## Content



Ten eerste heb ik alle content in de ejs file gezet. Dit betekent dat alle content van tekst tot afbeeldingen zichtbaar wordt. Het enige wat hier nog bij ontbreekt is dus de styling.

<img height="400" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/1b9144fb-4030-4146-920b-a67fcf73bd0e">

Aanwezigheidsoverzicht zonder styling

## Header met switch



Na het toevoegen van content aan de ejs file ben ik aan de slag gegaan met het eerste onderdeel van deze pagina: de header met toggle switch.

### Root & reset



Bij het beginnen aan dit onderdeel hoort ook het instellen van reset classes en root variables. Voor de root variables heb ik gebruik gemaakt van de geleverde kleuren in de styleguide.

```css
:root{
	--main-bg: #F3F4F6;
	--primary: #059669;
	--primary-text: #FFFFFF;
	--light-text: #374151;
	--light-border: #DDDDDD;
	--container-bg: #FFFFFF;
	--secondary: #960505;

	--container-radius: 8px;
	--btn-radius: 6px;
}
```

Verder heb ik een aantal reset properties toegepast op alle elementen.

```css
*{
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}
```

Ten slotte heb ik een font ingesteld met daarbij een `line height` van 1.4.

```css
body{
    background: var(--main-bg);
    font: 100%/1.4 "Helvetiva Neue", Helvetica, Arial, sans-serif;
    height: 100%;
}
```

### Switch



Nu alles reset classes en root variables zijn ingesteld kan ik beginnen aan de switch. Deze moet groen zijn als “Ingeklokt” actief is en rood als “Uitgeklokt” actief is. Ik maak gebruik van `labels` en een `input type checkbox` om deze switch te maken.

```html
<div class="view-button">
	<label class="color-switch">
		<input type="checkbox" name="color-mode" id="color-mode" value="1">
		<label for="color-mode" data-off="Ingeklokt" data-on="Uitgeklokt" class="switch-inner"></label>
	</label>
</div>
```

De CSS achter deze HTML code zorgt er vervolgens voor dat de switch er mooi uit komt te zien.

Als eerst geef ik het `label` met classnaam switch-inner een `width`, `height` en `background color`. Dit wordt de standaard achtergrond van de switch.

```css
.color-switch > label.switch-inner{
	width: 11rem;
	height: 2rem;
	background: var(--light-border);
	border-radius: var(--btn-radius);
}
```

De standaard state van de switch staat aan op “Ingeklokt”. Hier gebruik ik een :after voor om enkel “Ingeklokt” een groene background te geven. Ik gebruik daarnaast :before voor “Uitgeklokt”.

```css
.color-switch > label.switch-inner:after{
	content: attr(data-off);
	width: 5.5rem;
	height: 22px;
	background: var(--primary);
	color: var(--primary-text);
	border-radius: var(--btn-radius);
}

.color-switch > label.switch-inner:before{
	content: attr(data-on);
	width: 5.5rem;
}
```

![Untitled 1](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/4a6672ed-9af7-4f2d-aa59-2805c8005509)

Als er op de switch wordt geklikt, verandert de checkbox naar een `checked` state. Dit kan ik gebruiken in css met behulp van de `:checked` selector. Als de checkbox checked is en “Uitgeklokt” dus actief moet zijn, wordt de `switch-inner:after` van hierboven op `50% left` gezet en krijgt deze een rode background.

```css
.color-switch input[type="checkbox"]:checked + label.switch-inner:after{
	content: attr(data-on);
	left: 50%;
	background: var(--secondary);
}
```

![Untitled 2](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/83619239-cbe4-4a9e-86e9-b3128f4bd646)

## Navigatie (Mobile)



De mobile navigatie bestaat uit een fixed container aan de onderkant van de page. Hier staan icons i.p.v. tekst om te verwijzen naar de verschillende pages.

```css
.mobile-nav{
	position: fixed;
	bottom: 0;
	width: 100%;
	margin-bottom: 0.6rem;
}
```

```html
<nav class="mobile-nav">
		<ul>
			<li><a href=""><img src="/assets/docs.svg" alt="Docs icon" width="20" height="20"></a></li>
			<li><a href=""><img src="/assets/clock.svg" alt="Clock icon" width="20" height="20"></a></li>
			<li><a href=""><img src="/assets/check.svg" alt="Check icon" width="20" height="20"></a></li>
			<li><a href=""><img src="/assets/stopwatch.svg" alt="Stopwatch icon" width="20" height="20"></a></li>
			<li><a href=""><img src="/assets/burger-menu.svg" alt="Burger menu" width="20" height="20"></a></li>
		</ul>
	</nav>
```

![Untitled 3](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/cf0a32c9-ff64-4f63-b820-9350ce8a2bf7)

## Datum - fns library



Binnen dit project maak ik op een aantal punten gebruik van een vorm van tijdsnotatie. Hier maakt ik gebruik van een date library om dit proces makkelijker te maken.

### Aanwezigheidsoverzicht - Actuele datum



Deze datum is bedoeld om aan te geven om welke dag het gaat binnen het overzicht.

```html
<div class="clock-date">
    <p><%- today %></p>
</div>
```

Het is belangrijk dat de datum in de juiste tijdzone staat.

```jsx
const date = new Date()
const timeZone = 'Europe/Amsterdam'
const today = format(utcToZonedTime(date, timeZone), 'd-L-y')
```

![Untitled 4](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/2ad2035b-7fb2-41ec-b935-9613cb5dd63b)

### Parameter input - API call

Het ophalen van data uit de API vereist op een aantal moment een datum input, zowel start als eind tijd/datum.

```jsx
const zonedDate = utcToZonedTime(date, timeZone)
const start = formatISO(new Date(zonedDate), { representation: 'date' })
const end = formatISO(add(new Date(zonedDate), { days: 1 }), { representation: 'date' })
```

Deze start en end datum kan worden gebruikt om de in/uitgeklokte medewerkers op te halen uit de API.

```jsx
const punches = await dataFetch(`https://api.werktijden.nl/2/timeclock/punches?departmentId=98756&start=${start}&end=${end}`)
```

## Empty state



Er zijn niet altijd medewerkers in/uitgeklokt. Dit betekent dat er geen info in de punches endpoint staat. In dit geval moet er dus een stukje tekst komen te staan als opvulling. Ik check de length van de clockedIn array. Dit is de array met alle ingeklokte medewerkers.

```jsx
<% if (clockedInMwByIdArr.length > 0) { %>
```

Als deze groter is dan 1, dus er is minimaal 1 medewerker ingeklokt, wordt de lijst met cards normaal weergegeven. Als dit niet het geval is  wordt de empty card weergegeven.

```jsx
<div class="empty-card">
	<picture class="svg-wrap">
		<img class="svg-img" src="/assets/employees.svg" alt="" width="40" height="40">
	</picture>

	<div class="empty-card-content">
		<h2 class="empty-text">Er zijn geen medewerkers ingeklokt</h2>
	</div>
</div>
```

## Ingeklokte medewerkers



Het is van belang om de in- en uitgeklokte medewerkers van elkaar te scheiden. Dit maakt het namelijk makkelijker om verschillende views te maken voor beide.

### Basic data



Als eerste haal ik alle punches binnen. Deze hebben een type field en deze kan op “clock_in” of “clock_out” staan. Voor de ingeklokte medewerkers gebruik ik dus de punches waar het type “clock_in” is.

```jsx
const clockedIn = punches.data.filter(pu => pu.type === 'clock_in')
```

Dit zorgt ervoor dat alle ingeklokte medewerkers in een array komen te staan. Ik kan vervolgens door deze array heen loopen met een `forEach` . In deze forEach is het de bedoeling om de bij elke punch de juiste info per medewerker te zoeken.

Als eerste maak ik gebruik van een `.filter()` de juiste medewerkers eruit te filteren. Dit is gebaseerd op id.

```jsx
clockedIn.forEach(ci => {
	const medewerkers = employees.filter(em => em.id === ci.employee_id)
```

Vervolgens zoek ik de specifieke medewerkers op binnen deze medewerkers array. Dit doe ik met de `.find()` functie.

```jsx
const clockedInMw = medewerkers.find(mw => mw.id === ci.employee_id)
```

Nu ik een specifieke medewerker heb, kan ik aan de slag gaan met het toevoegen van de inklok informatie. Hieronder valt de tijd van inklokken, het aantal minuten/uren sinds inklokken en de naam van de medewerker. Ik maak gebruik van een clone array van het clockedInMw object.

```jsx
const clonedArrIn = {...clockedInMw}
```

Dit zorgt ervoor dat ik extra velden kan toevoegen, zoals ClockInTime & TimePastClockIn.

### Inkloktijd



Om deze extra velden te krijgen maak ik gebruik van de date-fns library. Hier kan ik makkelijk de datum formatteren op basis van tijdzone en weergave.

```jsx
const clockInTimeFormatted = format(utcToZonedTime(new Date(ci.timestamp), timeZone), 'HH:mm')
```

### Tijd sinds klok in



Nu ik de inkloktijd heb kan ik beginnen aan het uitrekenen van het verschil tussen inkloktijd en actuele tijd. Ook hier maak ik gebruik van de date-fns library, omdat deze ingebouwde functies heeft voor deze doeleinden.

```jsx
// Get the time past since clocked in
		const diffInMinutes = differenceInMinutes(utcToZonedTime(new Date(), timeZone), utcToZonedTime(new Date(ci.timestamp), timeZone))
		const diffInHours = differenceInHours(utcToZonedTime(new Date(), timeZone), utcToZonedTime(new Date(ci.timestamp), timeZone))

		if(diffInHours > 0){
			timePastClockIn = `ongeveer ${diffInHours} uur geleden`
		} else {
			timePastClockIn = `${diffInMinutes} minuten geleden`
		}
```

![Untitled 5](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/c7b26caa-c3fb-4b75-9694-ea2b65c7adcd)

### Add new fields to object

De inkloktijd en verstreken tijd sinds klok in zijn nu gedefinieerd. Dit betekent dat ik ze kan toewijzen aan fields binnen het clockedInMw object om daarna de cloned array te pushen naar de uiteindelijke array mwArrayIn.

```jsx
clonedArrIn.ClockInTime = clockInTimeFormatted
clonedArrIn.TimePastClockIn = timePastClockIn

mwArrayIn.push(clonedArrIn)
```

### Dubbele klok in



Als er een medewerker meerdere keren per dag inklokt moeten alle inklokmomenten onder elkaar komen te staan in een dropdown. Dit doe ik door eerste alle dubbele medewerker ID’s uit de clonedArrIn te filteren en deze in een aparte array te zetten.

```jsx
let seenMwIdsIn = []
if (!seenMwIdsIn.includes(clonedArrIn.id)) {
	seenMwIdsIn.push(clonedArrIn.id)
}
```

Vervolgens gebruik ik een `forEach` om elke medewerker uit de mwArrayIn array te filteren op basis van de id’s die in de seenMwIdsIn array staan. Deze medewerkers push ik naar de clockedInMwByIdArr en deze wordt doorgestuurd naar de index ejs file.

```jsx
seenMwIdsIn.forEach(id => {
    const clockedInMwById = mwArrayIn.filter(mw => mw.id === id)
    const clonedArrInById = [...clockedInMwById]
    clockedInMwByIdArr.push(clonedArrInById)
})

res.render("index", {employees, punches, mwArrayIn, mwArrayOut, clockedInMwByIdArr, clockedOutMwByIdArr, today, title:"Aanwezigheidsoverzicht"})
```

![Untitled 6](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/ab2a7438-896f-415d-8e9c-10b22f988f00)

De uitgeklokte medewerkers worden op dezelfde manier bepaald.

# Inklokken



Het aanwezigheidsoverzicht staat nu, en dus is het tijd voor het maken van een in/uitklok formulier. Binnen dit formulier zijn een aantal velden nodig om tot een succesvolle POST te komen. Er is een department id en een employee id nodig. Voor beide maak ik een select field, die alle mogelijke departments en medewerkers ophaalt uit de API.

```jsx
// Department
<select name="department" id="department" class="mw-afdeling">
	<% departments.forEach(ds => { %>
		<option value="<%- ds.id %>"><%- ds.name %></option>
	<% }) %>
</select>

//Employee
<select name="employee" id="employee" class="mw-afdeling employee-input">
	<% sortedEmployees.forEach(es => { %>
		<option value="<%- es.id %>"><%- es.name %></option>
	<% }) %>
</select>
```

De select options moeten ook nog op alfabetische volgorde komen te staan, om het zo makkelijker te maken om iemand te vinden.

```jsx
const sortedEmployees = employees.sort((a, b) => {
    if (a.last_name.toLowerCase() < b.last_name.toLowerCase()) {
        return -1
    }
    if (a.last_name.toLowerCase() > b.last_name.toLowerCase()) {
        return 1
    }
    return 0
})
```

![Untitled 7](https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/57d5cb0c-0957-4981-8b73-082785a12fdd)

De data uit de ingevulde formulier velden wordt doorgestuurd naar de /inklokken of /uitklokken route op de server.

```jsx
<form action="/inklokken" method="post" name="inklokForm" id="inklokForm" class="inklok-form">
```

Eenmaal op de server wordt de departmentId en employeeId omgezet naar een Number. Dit is het benodigde data type om een succesvolle POST te doen.

```jsx
const departmentId = Number(req.body.department)
const employeeId = Number(req.body.employee)
```

Vervolgens maak ik een object aan genaamd `postData` . Deze wordt meegestuurd met de POST functie en bevat alle benodigde data.

```jsx
const postData = {
	"employee_id": employeeId,
	"department_id": departmentId,
}
```

Dan rest enkel nog het uitvoeren van de postJson functie. Deze heeft 2 parameters nodig; een url om naar te posten en de post data.

```jsx
// /inklokken
postJson("https://api.werktijden.nl/2/timeclock/clockin", postData)

// Functie voor het posten
async function postJson(url, body) {
	console.log(2, JSON.stringify(body));
	return await fetch(url, {
			method: "POST",
			body: JSON.stringify(body),
			headers: {
				"Content-Type": "application/json",
				Authorization: `Bearer ${process.env.API_KEY}`,
			},
		})
		.then((response) => response.json())
		.catch((error) => error);
}
```

# Mapbox



Als laatste ben ik aan de slag gegaan met het toevoegen van geofencing voor het in/uitklokken. Dit zorgt ervoor dat medewerkers op een bepaalde locatie moeten zijn om in of uit te kunnen klokken.

## Mapstyle



Ik ben begonnen met het maken van een mapstyle. Dit kan heel makkelijk met de studio van mapbox. Ik heb gekozen voor een monochrome style in de lichte variant.

<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/05806f8d-6ac5-411e-86f5-9e5879933cae">

## Map toevoegen



Vervolgens ben ik aan de slag gegaan met het toevoegen van de map aan de website. Dit doe ik door middel van een div met id “map”. Deze div wordt opgevuld met de map van mapbox volgens mijn gekozen style. Daarbij heb ik ook controls toegevoegd om de locatie van de user te vinden.

```jsx
// HTML
<div id="map" class="map"></div>

// Client-side JS
mapboxgl.accessToken = '<%= mapToken %>'

const map = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/tristandm/clj6ax9yh004o01qo80o36in9',
    center: [4.889073,52.379765],
    zoom: 15
}).addControl(
    new mapboxgl.GeolocateControl({
        positionOptions: {
            enableHighAccuracy: true
        },
        trackUserLocation: true,
        showUserHeading: true
    })
)
```

## Dataset & Tileset



Na het toevoegen van de map aan de html, kon ik beginnen aan het toevoegen van een polygon. Deze polygon bestaat uit een aantal coordinaten, waar het toegestane gebied uit bestaat.

<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/57f94da5-a3c4-4091-874f-ec9a24242a76">

Dit heb ik toen verwerkt op de client side met de volgende code:

```jsx
map.on('load', () => {
  const mapArea = {
      "type": "Feature",
      "geometry": {
          "type": "Polygon",
          "coordinates": [
              [
                  [4.889073,52.379765],
                  [4.888665,52.379359],
                  [4.889245,52.379196],
                  [4.889616,52.379593],
                  [4.889382,52.379668],
                  [4.889073,52.379765]
              ]
          ]
      }
  }

  map.addSource('mapArea', {
      type: 'geojson',
      data: mapArea
  })

  map.addLayer({
      id: 'mapArea',
      type: 'fill',
      source: 'mapArea',
      layout: {},
      paint: {
          'fill-color': '#088',
          'fill-opacity': 0.8
      }
  })

  map.addLayer({
      id: 'outline',
      type: 'line',
      source: 'mapArea',
      layout: {},
      paint: {
          'line-color': '#000',
          'line-width': 2
      }
  })
})
```

Deze code maakt het toegestane gebied zichtbaar op de map van de website. Ook komt er een outline omheen om het nog duidelijker te maken.

<img width="600" src="https://github.com/Tristandemuijnck/proof-of-concept/assets/43402897/356d4a3d-a953-4c63-9f4a-3eeb70bea004">


🔐 Het checken of de locatie van de medewerker overeenkomt met de polygon is nog niet gelukt. Dit is een enchancement voor een later moment.

