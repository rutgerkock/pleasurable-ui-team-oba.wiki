# GitHub samenwerken
Voordat ik kon beginnen met bouwen moesten we een repo bouwen waar we in samen konden werken. Dit toen we op Tom zijn [repo](https://github.com/TomDeeterink1/pleasurable-ui-team-oba). Hier hebben we als eerst de basisbestanden erin gezet, zoals de JSON bestanden en de inrichting van het Server.js bestand. 

Vervolgens hebben we de mapjes zoals partials en public aangemaakt en CSS bestanden ingericht en de nav-bar die op elke pagina zichtbaar is toegevoegd. Daarna konden we verschillende branches maken en konden we die pullen om zelf aan te werken. Na even gedoe was dit gelukt en kon ik aan de slag.

# Routes bepalen
Nadat alle bestanden op de juiste plaats waren ben ik begonnen met routes maken, voor de 2 pagina's. Dit was even kijken want op de ene pagina moet alle data die ik gebruik en op de andere een specifiek deel van die pagina. Maar hier ben ik na even proberen uitgekomen en dit zijn de routes geworden.

```// Route voor individuele overview pagina.

app.get('/user-overview/:id', function(request, response) {
    const userId = request.params.id;
    fetchJson(apiProfile + `/${userId}?fields=*,linked_item.oba_item_id.*`).then((userData) => {
        response.render('user-overview', { data: userData.data });
    });
});


// Route voor overview pagina voor de familie

app.get('/user-all', function(request, response) {
    fetchJson(apiUrl + `/oba_profile?fields=id`).then((userData) => {
        const ids = userData.data.map(item => item.id);
        const users = [];
        ids.forEach(id => {
            users.push(fetchJson(apiProfile + `/${id}?fields=*,linked_item.oba_item_id.*`));
        });
        

        Promise.all(users)
            .then(linkedItemsArray => {
                linkedItemsArray.forEach(linkedItems => {
                });
                response.render('user-all', { data: linkedItemsArray });
            })      
    })
});
```


# User-all page
Ik ben begonnen met het bouwen van deze pagina aan de hand van mijn ontwerp, hier heb ik nagedacht over wat voor elementen mijn pagina uit zal gaan bestaan, en heb eerst een html skelet opgezet, met data, zonder CSS/JS. Ik liep tijdens het presenteren van de data tegen een probleem aan met het weergeven van de gelinkte items, [hier](https://github.com/rutgerkock/pleasurable-ui-team-oba/wiki/Testen#probleem-linked_items) staat hoe ik dat heb opgelost. Toen ik de correcte data had ben ik bezig geweest met de indeling zoals in mijn ontwerp. 

Ik ben daarna bezig geweest met het verrijken van de pagina met Javascript. Hier ben ik het langste mee bezig geweest. Ik voeg classes toe aan items die bijna terug zouden moeten gebracht worden, ik sorteer de items op datum en bereken het totale bedrag voor de gebruiker. Hier bereken ik bijv. het totale bedrag.

```
const totalAmount = user.data.linked_item.reduce((total, item) => total + parseFloat(item.oba_item_id.price), 0);
<p><strong>€ <%= totalAmount.toFixed(2) %></strong> totaal aan het lenen</p>

```

Ook verander ik de datums naar een prettiger te lezen formaat.
```
<li class="<%= classList %>">
    <div><%= item.oba_item_id.title %></div>
    <div><%= item.oba_item_id.auteur %></div>
    <div>
        %= itemDate.toLocaleString('nl-NL', { month: 'long', day: 'numeric', hour: 'numeric', minute: '2-digit' }) %>
    </div>
</li>
```


## JS uit nieuw design
Ik heb in mijn nieuwe ontwerp vanaf de basis rekening gehouden met het uitschakelijk van JS. Op deze manier voeg ik alleen bepaalde styling toe wanneer JS functioneert.

```
    .js-enabled .family-list li {
        width: 16vw;
        height: 24vw;
        flex-direction: row;
    }
    
    .js-enabled .hidden {
        opacity: 0;
        width: 0;
    }
```
```
document.addEventListener("DOMContentLoaded", function() {
    document.body.classList.add('js-enabled');
});
```
**Met JS:**
<img width="1455" alt="Screenshot 2024-05-29 at 10 31 45" src="https://github.com/rutgerkock/pleasurable-ui-team-oba/assets/114153177/5255d511-994c-40f8-a3e4-002516f14c2a">

**Zonder JS:**
![image](https://github.com/rutgerkock/pleasurable-ui-team-oba/assets/114153177/f26d6318-8192-41a9-9689-3ee8bb3ae6c0)

