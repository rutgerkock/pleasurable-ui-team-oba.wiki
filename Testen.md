# Performance
Ik heb op afbeeldingen verschillende formaten en manier van laden toegepast om grote afbeeldingen te verminderen in formaat. Als voorbeeld het inladen van de profielfoto's van de gebruikers. Hier geef ik ze een maximaal formaat en probeer ik verschillende bestandstypes. Als dit allemaal geen optie is valt hij terug naar een stnadaard ```<img>``` element, met een lazy-loading waarde, zodat de pagina geen last heeft van grote profielfoto's als de pagina geladen wordt.

```
<picture>
    <source srcset="https://fdnd-agency.directus.app/assets/<%= user.data.avatar %>?format=avif" media="(max-width: 160px)" type="image/avif">
    <source srcset="https://fdnd-agency.directus.app/assets/<%= user.data.avatar %>?format=webp" type="image/webp">
    <img src="https://fdnd-agency.directus.app/assets/<%= user.data.avatar %>" loading="lazy"/>
</picture>
```
![image](https://github.com/rutgerkock/pleasurable-ui-team-oba/assets/114153177/7861dcd1-1835-45dd-b001-748789a1a821)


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

# Feedback pull request 17/05/24
_TomDeeterink1 left a comment_

De code ziet er goed en organised uit Rutger! Gebruik je geen nesting? En welke overweging maak je hier in?

Ik zie in je user-all.ejs nog een style staan. Zet deze anders in je css!

Voorderest goed gewerkt, het ziet er strak uit!


_Daan645 left a comment_

Probeer met comments in je css te zeggen voor wek onderdeel het is, dit maakt het overzichtelijk.