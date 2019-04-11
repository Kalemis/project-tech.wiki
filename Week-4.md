## Config & Requirements

### Linters
In de les hadden we al wat uitgezocht over verschillende linters. Ik heb voor dit project gekozen voor ESLint, een volgens mij hele populaire linter. Ik heb bewust gekozen voor alleen een JavaScript linter en niet voor CSS aangezien ik mijn CSS op mijn eigen manier schrijf en best wel een hekel heb aan zoiets als beautyifier. 

Het installeren van de linter was niet heel lastig, sprak vrijwel voor zich. Vervolgens kreeg je in de command line een vragenlijstje met o.a. de vraag of je een standaard style guide wilde gebruiken. Na het lezen van [dit artikel](https://medium.com/@uistephen/style-guides-for-linting-ecmascript-2015-eslint-common-google-airbnb-6c25fd3dff0) heb ik gekozen voor google aangezien airbnb vooral voor React schijnt te zijn. Ook was ik gewoon benieuwd naar hoe Google dat deed.

### Requirement list
**- Wanneer ik op de overzichtspagina ben wil ik kunnen filteren zodat ik iemand kan vinden die past bij mijn criteria.**

- Om op de overzichtspagina te komen moet ik zijn ingelogd
- Ik wil kunnen filteren op leeftijd van hoog en laag en nieuwe profielen.
- Als de javascript het niet doet moet de filter optie nog steeds werken (server side)
