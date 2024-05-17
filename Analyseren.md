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

# Probleem linked_items
In de directus-database had ik het probleem met de linked_items koppeltabel dat die in plaats van de item id's gaf, kreeg ik nummers die elke keer optelde als ik iets toevoegde. Dat zag er in de json zo uit met de query ```https://fdnd-agency.directus.app/items/oba_profile/6?fields=linked_item```:
```
"data": {
    "linked_item": [
      21,
      22,
      23,
      24,
      25
    ]
  }
```

Ik gaf de items die gekoppeld waren aan een persoon op mijn pagina weer aan de hand van hun item id's, om het simpel te houden. Hierdoor kreeg ik bijv. de items 23, 24 en 25 in plaats van de daadwerkelijke items in de tabel. Na even met Justus te hebben gezeten waren we achter het probleem, de koppeltabel werkt anders dan ik had bedacht, en ik heb een andere query nodig in mijn browser om de goede data te krijgen.

De correcte query om de gewilde data te krijgen had dit moeten zijn: ```https://fdnd-agency.directus.app/items/oba_profile/6?fields=*,linked_item.oba_item_id.*```, hiermee krijg ik de data die ik wil:

```  "data": {
    "id": 6,
    "family_id": 1,
    "name": "Rutger",
    "avatar": "5242d0f7-9390-45af-8064-7021605cce56",
    "subscription": null,
    "adress": "teststraat",
    "city": "stad",
    "postal_code": "1444JJ",
    "phonenumber": "063333333",
    "email": "mail@mail.com",
    "linked_item": [
      {
        "oba_item_id": {
          "id": 3,
          "item_type": "book",
          "oba_link": null,
          "afbeelding": "055d4e33-54c5-4f3f-a3f9-77f0bb297176",
          "title": "Lord of the rings The two towers",
          "description": "<p>Building on the story begun in The Hobbit, this is the second part of Tolkien&rsquo;s epic masterpiece, The Lord of the Rings, featuring a striking black cover based on Tolkien&rsquo;s own design, the definitive text, and a detailed map of Middle-earth.</p>",
          "publisher": " HCOL",
          "language": "English",
          "characteristics": "Paperback",
          "subject": null,
          "ISBN": "9780261103580",
          "pica_number": null,
          "SISO": null,
          "editie": "6",
          "auteur": " J R R Tolkien",
          "vertaler": null,
          "genre": "Fantasy",
          "datetime": "2024-05-22T12:00:00",
          "aanmelden": false,
          "price": "11.00",
          "location": "England"
        }
      },
```

Dat loopt nog even door met andere data. Door deze query te gebruiken in mijn routes in server.js kreeg ik de correcte data op mijn pagina. Dat ziet er dan zo uit: ```(fetchJson(apiProfile + `/${id}?fields=*,linked_item.oba_item_id.*`));``` Hier loop ik voor elk ID in mijn lijst met gebruikers door de lijst met linked items heen, die ik dan verzend naar mijn pagina.

Hier een schets om aan te geven hoe de data liep en hoe dat fout ging, en nu goed gaat.
![image](https://github.com/rutgerkock/pleasurable-ui-team-oba/assets/114153177/fd62412c-94a3-40df-968c-1d92a494fe9f)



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
