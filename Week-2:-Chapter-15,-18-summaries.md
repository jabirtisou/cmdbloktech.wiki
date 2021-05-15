# Chapter 15: Handling Events

## Event handlers

Polling is een proces waarbij de computer telkens wacht totdat er op een key geklikt is. Het moet zich bezig houden met het wachten waardoor de software niet responsive aanvoelt. De meeste programmeurs willen dat liever vermijden.

Een betere manier is dat het systeem wordt op de hoogte wordt gesteld wanneer een event plaatsvind. Browsers doen dit door het toestaan van register functies als event handlers bij specifieke events.

```
<script>
  window.addEventListener("click", () => {
    console.log("Je hebt geklikt!");
  });
</script>
```

## Events and DOM nodes

Event listeners worden alleen opgeroepen als de event zich plaatsvindt in de context van het object als ze zijn geregistreerd.

```
<button>Klik mij</button>
<p>Geen handler hier.</p>
<script>
  let button = document.querySelector("button");
  button.addEventListener("click", () => {
    console.log("Button is geklikt.");
  });
</script>
```

Met removeEventListener wordt de handler weggehaald.

```
<button>Act-once button</button>
<script>
  let button = document.querySelector("button");
  function once() {
    console.log("Done.");
    button.removeEventListener("click", once);
  }
  button.addEventListener("click", once);
</script>
```

## Event objects

Een event object houdt specifieke informatie over de event. Als we willen zien welk muisknop ingedrukt is kunnen we kijken naar het event object's button property.

```
<button>Click me any way you want</button>
<script>
  let button = document.querySelector("button");
  button.addEventListener("mousedown", event => {
    if (event.button == 0) {
      console.log("Left button");
    } else if (event.button == 1) {
      console.log("Middle button");
    } else if (event.button == 2) {
      console.log("Right button");
    }
  });
</script>
```

##Propagation

Als een <button> in een <p> zit en ze beide een handler hebben. Dan gaat de meest specifieke als eerst. Dat is Propagation. Met stopPropagation kan je dit tegenhouden.

```
<p>A paragraph with a <button>button</button>.</p>
<script>
  let para = document.querySelector("p");
  let button = document.querySelector("button");
  para.addEventListener("mousedown", () => {
    console.log("Handler for paragraph.");
  });
  button.addEventListener("mousedown", event => {
    console.log("Handler for button.");
    if (event.button == 2) event.stopPropagation();
  });
</script>
```   

## Default actions

De meeste events hebben een standaard actie inbegrepen. Als je op een link klikt zal je doorverwezen worden naar de link's target. Als je een pijl naar beneden drukt zal je naar beneden scrollen op de pagina.

Bij de meeste events worden de event handlers van te voren aangeroepen voordat de default behavior zich plaats vindt. Als de handler dit niet wilt voordat de default behavior zich plaatst vindt dan kan de prevenDefault methode worden aangeroepen. Dit kan gebruikt worden om je eigen keyboard shortcuts te implementeren. 

```
<a href="https://developer.mozilla.org/">MDN</a>
<script>
  let link = document.querySelector("a");
  link.addEventListener("click", event => {
    console.log("Nope.");
    event.preventDefault();
  });
</script>
```

## Key events

Als een key op de keyboard word gedrukt wordt er op de browser een keydown event geactiveerd. Wanneer deze key wordt losgelaten krijg je een keyup event.

```
<p>This page turns violet when you hold the V key.</p>
<script>
  window.addEventListener("keydown", event => {
    if (event.key == "v") {
      document.body.style.background = "violet";
    }
  });
  window.addEventListener("keyup", event => {
    if (event.key == "v") {
      document.body.style.background = "";
    }
  });
</script>
```

## Events and the event loop

Een web worker is een JavaScript-proces dat naast het hoofdscript wordt uitgevoerd. Het wordt gebruikt om berichten heen en weer te sturen naar de server. Dit is bij gevallen waarin je tijdrovende scripts op de achtergrond wilt gebruiken zonder de pagina te bevriezen.

```
let squareWorker = new Worker("code/squareworker.js");
squareWorker.addEventListener("message", event => {
  console.log("The worker responded:", event.data);
});
squareWorker.postMessage(10);
squareWorker.postMessage(24);
```


# Chapter 18: HTTP and Forms
## The protocol

De Hypertext Transfer Protocol is de machiniste waardoor de data die requested en provided word op de World Wide Web. 
Als je een url invult en de server accepteert de connectie wordt dit terug gestuurd:
GET /18_http.html HTTP/1.1. 

Het begint met de methode en dat is GET als je iets wilt ophalen. POST is als je iets wilt versturen, PUT is het vervangen van data en delete is het verwijderen van data.

## Browsers and HTTP

Een gecompliceerde website kan gemakkelijk 10 tot 200 resources bevatten. Om in staat te zijn om dat makkelijk op te halen moet de browser enkele GET requests tegelijk aanvragen. 

HTML pagina kunnen forms bevatten. Dit laat gebruikers informatie invullen en naar de server toe versturen.

```
<form method="GET" action="example/message.html">
  <p>Name: <input type="text" name="name"></p>
  <p>Message:<br><textarea name="message"></textarea></p>
  <p><button type="submit">Send</button></p>
</form>
```

## Fetch

De interface waardoor de browser Javascript HTTP requests kan doen heet Fetch. Fetch wordt gebruikt bij de GET methode zonder te vragen naar een body.

## HTTP- Sandboxing

Browsers beschermt de gebruiker tegen requests ie een gevaar zijn. Bijvoorbeeld je opent speel.nl maar de site maakt een requeste naar jouw bank.
Je browser beschermt de gebruiker door alle scripts uit te schakelen die HTTP requests doen naar andere domeinen.

Maar servers kunnen in hun header een response opnemen waarin staat dat het wel toegestaan is om requests te doen aan andere domeinen:

```Access-Control-Allow-Origin: *```

## Security and HTTPS

Het is belangrijk dat gebruikers in veiligheid hun wachtwoord kunnen invullen of de Iban nummer bij het overmaken van geld zonder dat eraan geknoeid is. Voor zulke zaken is HTTP niet genoeg.
De veilige protocol voor http is HTTPS. Het gaat op een manier die het moeilijker maakt om te lezen of ermee te knoeien.


## Focus

Bij het indrukken op een element wordt deze actief door middel van de focus methode. Hiermee kan je kiezen welke velden keyboard focus krijgen. 
Bijvoorbeeld je kan alleen typen in een tekstveld als deze op focus is.

##Storing data client-side

Met localStorage kan je data toevoegen aan een pagina, zonder dat het weggaat wanneer je de pagina reload. Maar als de pagina afgesloten wordt is de data weg. Browsers hebben een limiet hoeveel data in de localStorage bewaard kan blijven. 

```
localStorage.setItem("username", "marijn");
console.log(localStorage.getItem("username"));
// → marijn
localStorage.removeItem("username");
```
