# Scope 


In JavaScript heb je een concept genaamd scope. Door middel van scope kan je goede code maken en errors beperken. Scope definieert de toegankelijkheid van een variable. Variable zijn onder andere de const, var, let maar ook functies en objects. 

Er zijn twee soorten scope: de local en de global.
Binnen Javascript zijn er twee verschillende type scope

Bij een globale scope, is de variable bereikbaar in het hele javascript document, binnen de functie en buiten de functie. De variable wordt dan buiten de code gedefinieerd. Bij een lokale scope is het alleen bereikbaar binnen de functie zelf. 

Hieronder staan voorbeelden om het beter te kunnen begrijpen:

## Global scope

Bij global scope is de variable die buiten de functie wordt gedefinieerd (meestal boven aan de js document) bereikbaar in het hele document. Deze variabelen kunnen overal in je code gebruikt worden, ook in functies. Dit zie je terug in het onderstaande voorbeeld.

```
var printString = 'Hello world!';
console.log(printString) // Console: 'Hello world!'

function print() {
  console.log(printString);
}

print(); // Console: 'Hello world!'
```

In het voorbeeld zie je dus dat printString binnen en buiten de functie werkt dit is een voorbeeld van Global scope.

## Local scope

Local scope heb je in twee soorten de function scope en de block scope.

### Function scope
Variabelen die niet binnen een functie gedefinieerd zijn, zijn beschikbaar binnen het hele document. Maar variabelen die binnen de functie gedefinieerd worden zijn alleen beschikbaar binnen de functie zelf. Die zijn dus lokaal in de functie zelf. Ze staan dus lokaal in het specifieke blok. Dit zie je terug in het onderstaande voorbeeld:

De variable is bruikbaar binnen de functie scope. Buiten de functie kan je ze niet gebruiken. 
```
function print() {
  var printString = 'Hello world!';
  console.log(printString);
}

print(); // In de console: 'Hello world'

console.log(printString); // undefined
```

Bij de tweede console.log wordt er een undefined terugegeven en niet als de print() dat er hello world wordt getoond. Dit komt omdat de variable printString binnen de {} staan van de functie print. Hij wordt als het ware binnen de functie gehouden en niet buiten de functie herkent. 

### Block Scope

Bij een blockscope werkt het net als bij een function scope. Het verschil is dat het geen function is maar worden er statements gebruikt zoals de if, for of de while. Binnen de statements kan je de variable gebruiken er buiten niet. De statements worden aangemaakt doormiddel van curly braces {}. Dit zie je terug in het onderstaande voorbeeld:

```
if (true) {
  const printString = "Hello world";
  console.log(printString); // Console: 'Hello world!'
}
console.log(printString); // undefined
```

Bij een block scope is de var niet bruikbaar. Alleen de let en de const zijn toegankelijk binnen de scope. 


## Bronnen

* Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/

* Arora, S. (2019, 1 april). Understanding Scope and Scope Chain in JavaScript - Bits and Pieces. Medium. https://blog.bitsrc.io/understanding-scope-and-scope-chain-in-javascript-f6637978cf53

* Okiche, E. (2019, 6 september). I would try to explain lexical scope in plain English. Wish me luck. DEV Community. https://dev.to/fleepgeek/i-would-try-to-explain-lexical-scope-in-plain-english-wish-me-luck-4j06

* Rivera, C. (2019, 2 mei). Trying to Understand The Different Types of Scopes In JavaScript. Medium. https://medium.com/@ccrive10/trying-to-understand-the-different-types-of-scopes-in-javascript-3f9cef358c2f

# Context

Scope en context worden vaak door elkaar gehaald. Als er wordt gepraat over scope dan heeft het te maken met de toegang binnen functies. Context heeft te maken met de Object. De waarde binnen een object waar iets wordt uitgevoerd. 

Met `this` kan je de waarde van de object representeren. Zoals wij dat doen met de letterlijke betekenis van this dus met 'dit'.

In de voorbeeld hieronder wordt de auto.bouwjaar() functie aangeroepen die in het object staat. In het object zit de console.log. In de console log wordt `this` gebruikt om het merk en bouwjaar aan te roepen binnen het object Auto. Dit zou je kunnen zien als:

this.merk = auto.merk

this.bouwjaar = auto.bouwjaar

Je ziet dat `this` ervoor zorgt dat de object wordt gerepresenteerd. De object is auto.

```
var auto = {
  merk: 'Mercedes',
  bouwjaar: '2019',
  merkBouwjaar: function () {
    console.log(
      'De auto ' + this.merk + ' heeft een bouwjaar van ' + this.bouwjaar
    );
  },
};
auto.merkBouwjaar(); // Console: De auto Mercedes heeft een bouwjaar van 2019
```


### Call

Door middel van een call kan je losse functies en objects met elkaar binden om `this` te kunnen gebruiken. Je ziet in de voorbeeld hieronder dat in de functie welkeAuto een log wordt uitgevoerd met `this.merk` erin. Maar de merk kan niet getoond worden omdat de functie los staat van het object waar auto in staat. Dus met een call zorgen we ervoor dat de functie het object gebruikt om merk te tonen.

```
var welkeAuto = () ={
 console.log(‘De Auto is een  ’ + this.merk);
});
var auto = {
    merk: 'Mercedes',
    bouwjaar: '2019'
};

welkeAuto.call(auto)
```

### Apply

Apply wordt gebruikt net als een call. Maar de apply is speciaal om meerdere argumenten mee te geven aan functies zoals arrays. 

```
var mijnGarage = function(auto1, auto2, auto3) {
    console.log('In mijn garage heb ik drie auto's staan: ' + auto1+ ', ' + auto2+ ', ' + 'auto3 + '.');
};

var autos = ['Mercedes A klasse', 'Volkswagen Golf', 'Audi a4']

mijnGarage.apply(autos)

```

### Bind


When called on a function, .bind() sets a this context and returns a new function of the same name with a bound this context.

Wat bind anders maakt van apply en call is dat je bij bind een nieuw functie gebruikt in plaats van dat je de oorspronkelijke functie gebruikt. 

```
var welkeAuto = function () {
 console.log('De Auto is een  ' + this.merk);
};

var auto = {
 merk: 'Mercedes'
}

var welkeAuto = welkeAuto.bind(auto);
welkeAuto(); // Console: De auto is een mercedes

```
Nu elke keer wanneer welkeAuto() uitgevoerd wordt zal er Mercedes getoond worden omdat this gebonden is met auto.
## Bronnen

* freeCodeCamp.org. (2020, 1 juni). How to understand the keyword this and context in JavaScript. https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/
* MDN. (2021, 5 mei). This - JavaScript | MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
* How to Eyeball Your ‘This’ Context in Javascript by zach.dev https://gist.github.com/zcaceres/2a4ac91f9f42ec0ef9cd0d18e4e71262