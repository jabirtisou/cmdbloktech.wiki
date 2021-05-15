# Chapter 4: Data Structures: Objects and Arrays

## Arrays
Array is een lijst om meerdere waardes in op te slaan. Je typt het als een lijst van waardes tussen de square brackets en gescheiden door de komma's.

`let tafelVanVijf = [ 5, 10, 15, 20, 25];`

De index begint bij 0 in plaats van 1. Om de eerste waarde te tonen doe je dat dus met 0. 

`console.log(tafelVanVijf[0]);`

## Properties

Met een property kan je de lengte van een array ophalen. 

`console.log(tafelVanVijf.length);`

Je kan de lengte ook ophalen door deze tussen brackets en quotes in te vullen.

`tafelVanVijf["length"];`

Alle JavaScript waardes hebben properties behalve null en undefined. Als je deze waardes wilt ophalen, krijg je een error:

`null.length;` → TypeError: null has no properties

## Methods


Elke string heeft de property toUpperCase en toLowerCase property. Bij toUpperCase krijg je een string terug in hoofdletters. En bij toLowerCase krijg je een string terug in kleine letters.

```
let boom = "Boom";

console.log(boom.toUpperCase()); → BOOM

console.log(boom.toLowerCase()); → boom
```

Met een push method voeg je waarden toe aan een array. 

```
let getallenLijst = [1, 2, 3];

getallenLijst.push(4);

getallenLijst.push(5);

console.log(getallenLijst); → [1, 2, 3, 4, 5]
```

Met een pop method verwijder je de laatste waarde uit een array.

```
console.log(getallenLijst.pop()); → 5

console.log(getallenLijst); → [1, 2, 3, 4]
```

## Objects

Waardes van een object is een verzameling van properties. Om een object te maken, gebruik je accolades als uitdrukking.

```
let mijnAuto = {
    merk: 'Mercedes',
    model: 'C Klasse',
    bouwJaar: 2012,
}

console.log(mijnAuto.merk); → Mercedes
```

Met de delete operator verwijder je de aangewezen property uit een object.

```
delete mijnAuto.bouwJaar

console.log(mijnAuto.bouwJaar); → undefined
```

Met de in operator vraag je of de aangewezen property aanwezig is in het object.

```
console.log("bouwJaar" in anObject); → false

console.log("merk" in anObject); → true
```

## Array loops

Door middel van loops kan je elke waarde tonen van een array.

Methode 1:

```
for (let i = 0; i < klassenLijst.length; i++) {

    let naam = klassenLijst[i];

    console.log(naam[i]);

}
```

Methode 2:

```
for (let naam of klassenLijst) {

    console.log($ {
            "entry.naam.length"
        }
        naam.);

}
```
## JSON

JSON wordt gebruikt als data opslag en communicate format op het web, ook in andere programmeertalen dan JavaScript.
JSON lijkt op JS als het gaat om arrays en objecten schrijven met een paar verschillen. Alle property's doe je met dubbel quotes "".

```
{
  `"squirrel": false,`
  `"events": ["work", "touched tree", "pizza", "running"]`
}
```
En alleen simpele data expressions zijn toegestaan geen functions calls, bindings of commentaar

# Chapter 13: JavaScript and the Browser

Computer netwerk is bestaat sinds 1950. Als je kabels tussen twee of meer computers verbind en je staat toe om data door de kabels heen te sturen dan ben je instaat om wonderbaarlijke dingen te doen. Maar als je ze verbindt over het hele planeet zal het nog beter zijn. Dit heeft geresulteerd in een netwerk genaamd _**het internet**_.

_**Een netwerk protocol**_ is een stijl communicatie op een netwerk. Er zijn protocollen voor het versturen van mails, ontvangen van mails, het delen van bestanden en zelfs het besturen van computers die geïnfecteerd zijn door malicious software. 

_**Hypertext Transfer Protocol (HTTP)**_ is een protocol voor het ontvangen van informatie zoals webpagina's, chunk van info en afbeeldingen. De protocol vraagt informatie aan met een request.  

`GET /index.html HTTP/1.1`

_**HTTP**_ zorgt ervoor bij dat je bits kunt plaatsen en ze in de juiste volgorde op de juiste bestemming kunt laten aankomen. Dit gaat lang niet altijd goed. _**De Transmission Control Protocol (TCP)**_ helpt met dit probleem. Alle internet verbonden apparaten gebruiken dit en is de meest gebruikte communicatiemiddel op het internet. 

Een TCP-verbinding werkt als volgt: computer 1 moet wachten of luisteren voordat andere computers tegen computer 1 gaat praten. Om tegelijkertijd naar verschillende soorten communicatie te luisteren heeft elke luisteraar een port.
Een andere computer kan verbinden door het gevruiken van de juiste port. Als de target machine bereikt kan worden en het luistert op die port dan is de verbinding succesvol aangemaakt.
De luisterende computer is de _**server**_ en de verbonden computer is de _**client**_.

Het _**World Wide Web (WWW)**_ is een pakket van protocollen en formaten dat ons toestaat om pagina's te bezoeken in een browser. De Web is een deel van de naam omdat het refereert dat pagina's gemakkelijk met elkaar kunnen verbinden. 
Om deel te nemen aan het WEB heb je een machine nodig om te verbinden aan het internet en die luisteren op port 80 met een HTTP protocol zodat andere computers kunnen vragen naar documenten.
Elk document op het WEB is vernoemd door een _**Uniform Resource Locator (URL)**_. 

Url:
http://eloquentjavascript.net/13_browser.html

Protocol: http://

Server: eloquentjavascript.net/

Path: 13_browser.html

Machines die verbinden met het internet krijgen een unieke _**Ip adres.**_ Dit is een nummer die gebruikt kan worden om berichten te versturen naar die machine. 149.210.142.219 or 2001:4860:4860::8888.

_**Hypertext Markup Language (HTML)**_ is het format van de document dat opgevraagd wordt door de machines voor de webpagina's. HTML bestaat uit tekst en informatie over het structuur van het document.


### Chapter 14 The Document Object Model

Een HTML document is een verzameling van boxes. Het bestaat uit een head, body en footer. Deze structuur zorgt voor duidelijkheid waardoor het dom het makkelijker kan lezen. Het Document Object Model (DOM) is een datastructuur die de HTML document weergeeft. 

![](https://github.com/jabirtisou/CMDBlokTech/blob/main/wiki_images/HTML%20Structuur.png)

Het DOM ziet is net als een boom. De elementen zijn gestructureerd binnen het DOM met een hiërarchie van HTML. HTML elementen kunnen opgemaakt worden door CSS. JS kan CSS properties ook manipuleren.

In JavaScript kan je ook HTML elementen veranderen. Elk object heeft een die parentNode property en elk element heeft een childNodes property. Hiermee kun je navigeren door de verschillende elementen. Met de volgende properties kan je door de tree navigeren:
firstChild, lastChild, nextSibling en previousSibling.

De querySelector geeft het eerste element in het document dat overeenkomt met de opgegeven sector. Dit is gebruikelijk als je een specifiek element wilt aanroepen.

De querySelectorAll methode, wat gedefinieerd is op zowel het document object als element nodes, neemt een selector string en geeft een NodeList terug met alle elementen waarmee het overeenkomt.



