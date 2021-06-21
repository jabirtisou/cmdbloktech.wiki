# 📚Linters

Linters zijn er om je code die je maakt zonder errors en issues te schrijven. Linters maken je code als het ware clean. Ze markeren je code dat er een fout bevat die verbeterd moet worden. Je kan het zo instellen dat je linter het automatisch doet na het opslaan van je code of dat je het handmatig doet door je regel te selecteren. Linters zijn zeer handig om potentiële errors te voorkomen. Het helpt je als codeur als je een puntkomma of ergens een haakje vergeet. Samen met mijn formatter [Prettier](https://prettier.io) die ervoor zorgt dat mijn code mooi per regel uitziet wordt ervoor gezorgd dat mijn code er super professioneel uitziet. Ik ben gaan zoeken naar een linter die helpt met mijn Javascript code. Ik heb er twee gevonden waar ik eentje uit ga kiezen.

## 🕵🏼‍♂️ Eslint vs Jshint

Ik heb op internet gezocht wat de verschillen zijn tussen Eslint en Jshint. Ik heb gevonden dat Eslint het populairste linter is op dit moment maar waarom? Volgens mijn onderzoek zijn de rules van jshint lastig te configureren het is moeilijk te begrijpen. Eslint is kwa rules duidelijker en heeft er veel meer. Het is flexibeler en meer te configureren naar eigen smaak. Het is mogelijk om in Eslint je eigen rules te schrijven. En het belangrijkste is dat Eslint duidelijkere error messaging heeft. Het laat zien welke regel een error veroorzaakt.


# 🛠 Eslint

Na mijn onderzoek heb ik gekozen voor Eslint. Ik heb het geïnstalleerd als extensie in Vscodium maar het is ook mogelijk om eslinter als dev dependentie te installeren. De bugs worden weergegeven aan de hand van je eigen instellingen. Het was te makkelijk te installeren en te configureren. Ik heb ingesteld dat Eslint automatisch mijn code formatteert. Bij het handmatig instellen laat Eslint zien dat de code een fout bevat door middel van de rode lijn onder de code. 
In het bestand .eslintrc.js heb ik mijn configuratie staan. Ik heb prettier erin verwerkt, dat ik gebruik wil maken van 'single quaotes' ipv dubbel quotes en een tab breedte van 4. Deze configuratie wordt uitgevoerd na het opslaan van mijn code.

```
module.exports = {
  env: {
    browser: true,
    commonjs: true,
    es2021: true,
  },
  rules: {
    'prettier/prettier': [
      'error',
      {
        trailingComma: 'es5',
        singleQuote: true,
        printWidth: 120,
        tabWidth: 4,
      },
    ],
  },
};
```


<img src="https://github.com/jabirtisou/cmdbloktech/blob/main/wiki_images/eslint1.png" width="50%"/><img src="https://github.com/jabirtisou/cmdbloktech/blob/main/wiki_images/eslint2.png" width="50%" />


<img src="https://miro.medium.com/max/2800/1*3AdbbRN3GoTbz72XqfO96g.png" width="30%"/>

### Bronnen
* From JShint to Eslint https://medium.com/@sheldonled/from-jshint-to-eslint-8a0a135fa2bf
* Jshint vs Eslint https://www.slant.co/versus/8627/8628/~jshint_vs_eslint

