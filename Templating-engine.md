# Wat is een template-engine?

Een template engine is voor het opbouwen van dynamische HTML-templates. In een template wordt de structuur beschreven waarin informatie moet worden getoond. Via semantische tags wordt aangegeven waar dynamische content geplaatst moet worden en op welke manier deze content moet worden weergegeven. De programmeur beschrijft dus in het template op welke manier informatie moet worden getoond. Een template engine werkt tijdbesparend, omdat je in een document stukken kunt inladen in plaats van stuk voor stuk html schrijven.

## Welke template-engine?

Van school heb ik een [lijst](https://expressjs.com/en/resources/template-engines.html) gekregen van engines die ik kon onderzoeken om een keuze te gaan maken.

Ik heb react, pug en ejs onderzocht.


***


### React
React staat bekend als een bekende framework dus dacht ik om dan maar react als template engine te gebruiken. Dit is mij gelijk afgereden omdat het supper pittig is om te gebruiken als beginner.

Voorbeeld:
```doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5)
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.
```

***

### EJS

School heeft mij aangereden om deze template engine te gaan gebruiken. In de tutorials lijkt deze makkelijk te gebruiken in html.
```<% if (user) { %>
    <h2><%= user.name %></h2>
<% } %>
```

```
<p><%=: users | map:'name' | join %></p>


```

***

### Pug
School heeft mij ook aangereden om deze template engine te gaan gebruiken. In de tutorials lijkt deze toch wat moeilijker dan ejs.

```
doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5)
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.
```

## Conclusie
Ik heb EJS gekozen door het aanraden van school. Maar ook omdat deze template engine het makkelijkst uit ziet om het te gaan gebruiken in html.