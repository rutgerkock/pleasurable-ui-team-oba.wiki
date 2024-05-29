# Sprintplanning
## Week 1
* Nadenken over en beginnen aan het maken van een pleasurable UI.
* Nadenken over en verder werken aan het enhancen van de website.
* Indelen project board.
* Aanmaken van een repo om in samen te werken/repo-bestanden indelen

## Week 2
* Doorwerken aan taken van week 1.
* Samenvoegen van code.

## Week 3
* Afronden taken.
* Sprint review.


# Samenwerken
We werken op Tom zijn github-repo via branches en een project board.

# Project Board
We werken met het team op een project board waar we taken verdelen en inzicht hebben in wat er gedaan moet worden. Zie: [Project Board](https://github.com/users/TomDeeterink1/projects/3/views/1)



# Kampvuursessie 16/6/24
Kampvuursessie na week 1 om de samenwerking en het progress te bespreken.

## Wat willen jullie opleveren?
Een website voor de Oba waar de gebruiker inzicht heeft in wat er geleend wordt, kan zien wat er te lenen valt en een overzicht voor het hoofd van de familie. In dat overzicht moet het hoofd zicht krijgen in wat er door de hele familie geleend wordt. Dit willen we toegankelijk maken voor verschillende gebruikers op verschillende apparaten op verschillende browsers met verschillende netwerken. 

## Hoe ver zijn jullie?
We hebben het grootste deel van de pagina's af, deels moeten er kleine dingen toegevoegd worden, zoals het verbeteren van de mobiele weergave op de overzicht pagina voor het gezinshoofd. Ook moeten we vandaag of de komende dagen alles samenvoegen op de main-branch.

## Wat moet er nog gedaan worden?
Wat er nog gedaan moet worden is het samenvoegen van de code en kleine dingen op de pagina's afmaken.

## Hoe gaat de samenwerking? Wat gaat goed? wat kan beter?
Samenwerking gaat goed. We hebben een duidelijke taakverdeling waar we ons aan houden. Werken via pull-requests gaat goed, was beetje ingewikkeld maar we hebben bedacht dat we de code samenvoegen via Tom, zodat overzicht bewaard blijft. Ook hebben we afspraken gemaakt over de manier waarop we ID's geven en css indelen. 

En wat er beter kan, het afstemmen van de designs. Dat hadden we direct moeten doen. Nu een week later loopt het een beetje uit elkaar. We hebben wel designs besproken in Teams maar misschien niet kritisch genoeg waardoor we nu dingen moeten bijdraaien.

![image](https://github.com/rutgerkock/pleasurable-ui-team-oba/assets/114153177/fe6c93d6-1c7e-4af6-867a-2e78c3153ca0)


# Code afspraken
- De root variabelen gebruiken voor veel terugkomende styling
- Per onderdeel dat je bouwt zet je de  naam ervan in de comments (css), bijvoorbeeld header bij alle styling van de header
- kebap-case bij classes en css gerelateerde namen
- camelCase bij id's en javascript gerelateerde namen
- Declaration stops; (css)
na elke regel css een semicolon plaatsen ;
- Rule seperation
Elke keer dat er een nieuwe css rule komt moet er een wit ruimte tussen
- Logishe benamingen
Benamingen moeten te maken hebben met de functie / /feature die je bouwt zodat het makkelijk te begrijpen is voor anderen die naar je code kijken.
- CSSen JS bestanden hebben dezelfde naam als de pagina.js / css

# Design afspraken
- We houden ons aan het algemene design.
Zodra er wijzigen zijn in design dient dit overlegt te worden.
- Margins, paddings standaard kleuren etc halen we uit de root
Dit zodat alles overal hetzelfde eruit ziet.
- Images van items hebben allemaal de zelfde width en height
- Alle dynamische images hebben een hover animatie met een scale van 1.2

## Wat willen we opleveren voor donderdag sprintreview
- Zelfde styling voor tegels (border radius en formaat)
tegel styling:
border-radius: var(--radius-small);
    width: 16vw;
    height: 24vw;
    min-width: 200px;
    min-height: 300px;
    padding: var(--small);
    elke tegel 1/1.5 aspect ration  + radius small

- Darkmode moet over hele website werken
- Overal hetzelfde menu
- Namen van bestanden (css js) veranderen naar pagina naam
- css overzichtelijker maken
- Overal zelfde animatie stijl
- Overal zelfde lettergroottes
in de main css zetten

