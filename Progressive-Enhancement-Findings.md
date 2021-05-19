# Wat is Progressive Enhancement

Progressive enhancement is een principe binnen de webdevelopment dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken zoals javascript en css, toch zullen werken in browsers waarin deze technieken niet worden ondersteund. 

Bij progressive enhancement wordt bij webapplicatie eerst een basisversie ontwikkeld. Deze basisversie is gebaseerd op alleen HTML die volledig werkt voor bezoekers met verouderde browsers, functiebeperkingen, of bepaalde technieken zoals JavaScript hebben uitgeschakeld. De extra functionaliteiten  die de gebruikservaring en de werking van de gebruikersinterface verrijkt worden later toegevoegd als laag bovenop de basisversie.

Dit kan je vergelijken met een stuk taart. Als je de cake hebt is de functie eigenlijk al werkend. Hij is dus al eetbaar. Maar we kunnen bij de cake extra dingen nog toevoegen zoals de marsepein en als laatst de kaartjes. Met de html moet de applicatie al kunnen functioneren maar om het af te maken doen we css en javascript bij.
Het eerste stuk op de afbeelding van de taarten is de html. De tweede html + css. En de laatste is html + css + javascript.

<img src="https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_javascript.png?format=jpg&quality=90&v=1487158840" />

De html moet semantisch worden opgesteld en de hoeveelheid broncode moet beperkt worden gehouden. De informatie en basisfunctie dient beschikbaar te zijn in alle browsers. Er moet op eerste plaats worden gekeken naar de content. De content moet duidelijk en goed werken in elke browser. Er kan worden gekeken naar de vormgeving met css.

<img src="https://github.com/jabirtisou/cmdbloktech/blob/main/wiki_images/progressive.png" />

## Graceful degradation

Bij graceful degradation wordt er ook gekeken naar de verouderde browsers die geen javascript ondersteunen of css. Alleen gaat dit andersom dan bij progressive enhancement. Bij graceful degradation wordt de applicatie eerst voor moderne browsers gemaakt en wordt er later pas gekeken naar verouderde browsers.
Graceful degradation gaat er vanuit dat alle gebruikers voor een goed werkende website hun software maar up-to-date moeten hebben. Iets dat niet altijd mogelijk is. Bij progressive enhancement is een volledig product voor alle gebruikers juist het vertrekpunt.

## Mijn Progressive Enhancement
In mijn applicatie heb ik progressive enhancement toegepast. Hieronder de bindmatch pagina. Bij foto 1 wordt er alleen gebruik gemaakt van HTML. Bij foto 2 is CSS toegevoegd en bij foto 3 JavaScript. Door middel van de javascript wordt er maar 1 user getoond.


<img src="https://github.com/jabirtisou/cmdbloktech/blob/main/wiki_images/ProgressiceEhanc.png" width="30%"/>
<img src="https://github.com/jabirtisou/cmdbloktech/blob/main/wiki_images/ProgressiceEhanc2.png" width="30%" />
<img src="https://github.com/jabirtisou/cmdbloktech/blob/main/wiki_images/ProgressiceEhanc3.png" width="30%" />