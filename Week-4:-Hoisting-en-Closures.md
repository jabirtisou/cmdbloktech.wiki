# Hoisting

In Javascript kan een element gebruikt worden voordat het gedeclareerd is. Dit is in tegenstelling tot andere codeertalen niet zo. Waarom dit wel bij javascript is komt door het Hoisting. Hoisting zorgt ervoor dat automatisch alle elementen bovenaan worden gezet. Door hoisting wordt er veel bugs ontweken of dat de code totaal niet werkt. Het nadeel hier van is dat het wat langer kan duren om je JavaScript in te laden als er veel hoisting plaats vindt.

Dit zie je terug in het onderstaande voorbeeld:

```
vijf = 5;           // Definieer vijf als 5

console.log(vijf)   // Console: 5

var vijf;           // Declareer vijf
```


```
var vijf;           // Declareer vijf

vijf = 5;           // Definieer vijf als 5

console.log(vijf)   // Console: 5
```

Zoals je in het eerste voorbeeld ziet dat het dus werkt. De waarde wordt toegekend boven het aanroepen ervan en de variabele wordt onder het aanroepen gedeclareerd door hoisting. In het tweede voorbeeld wordt de declaratie van de variable en het definereren ervan een waarde gedaan boven het aanroepen dus zonder hoisting. 


Het is wel belangrijk dat de waarde wordt toegekend boven het aanroepen van de variable anders zal het niet werken:
```
console.log(vijf)

var vijf = 5 // Console: undefined
```

## Let en Const

Let en const werken anders als het gaat om hoisting. Door hoisting worden Let en const ook naar het begin van de scope geplaatst maar worden niet gestart. De code weet dat de variabele bovenin staat maar nog niet gebruikt kan worden totdat deze is gedeclareerd. 

```
vijf = 5;
Let vijf;

Console.log(x)  // print    referenceError: cannot acces uninitialized variable
```

```
vijf = 5
Const vijf;

Console.log(vijf) // Deze code wordt niet uitgevoerd.
```

## Bronnen


* JavaScript Hoisting. (z.d.). W3schools. https://www.w3schools.com/js/js_hoisting.asp

* Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:%7E:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local

# Closures


Closure is een JavaScript term die te maken heeft met de vorige uitgelegde principes. Het maakt het mogelijk om in een functie een variabele te hebben die wordt beschermd door de scope van de functie. Closure zorgt ervoor in javascript dat de binnenste functie de variabele van de buitenste functie kan benaderen. Dit wordt een scope chain genoemd. Een nested functie die toegang krijgt tot een variable die in de buitenste functie staat. De buitenste functies worden enclosing functions genoemd waarbij closure toegang geeft tot buitenfuncties.

Closure heeft drie scope chains:

Het wordt benaderd binnen de eigen scope dus binnen de {}, het kan variabelen uit de buitenste functies benaderen en het kan global variabele benaderen.

```
function opStraat() {   
   var y = 2;
   function thuis() {
      var x = 4;
      console.log(x+y);
   }
   return thuis;
}

var buiten = opStraat()
```

De twee functies thuis() en opStraat() zijn twee verschillende functies. Thuis is een binnen functie die is genest en opStraat is de buitenste functie. 
Function thuis() definieert x als 4 en geeft een console log om X op te tellen met y. Function thuis bevindt zich in de function opStraat dus in de buitenste functie. De functie wordt alleen teruggeven door de return en niet uitgevoerd omdat het geen haakjes heeft (). Buiten de functies wordt opStraat wel uitgevoerd. De variable werkt alleen als de functies wordt aangeroepen. Als de functie opStraat() wordt gestart wordt var y gelezen als de taak volbracht is dan gaat het door naar functie thuis() en wordt var x gelezen.
De variable x wordt aangemaakt en krijgt de waarde 4. De console log zoekt naar x en y. De y staat er buiten maar neemt dit op door closures.
Closures zorgt ervoor dat de binnenste functie en variable de buitenste kunnen pakken. De binnenste functie houdt door de enclosing functie de scope chain, wanneer opStraat() uitgevoerd wordt. 

## Bronnen


* Closures - JavaScript | MDN. (2021, 27 april). Developer.Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4