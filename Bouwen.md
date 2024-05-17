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