Allereerst is dit het ontwerp van de flow van het project.
![Wireflow](https://github.com/beaupd/the-web-is-for-everyone-PE-crud-form/blob/main/wiki/flow.jpg)
De schets hierboven is een schets van de het enhanced design met 4 flows van functionaliteiten:
* CREATE -> een entry creeëren.
* READ -> de entries bekijken en eentje individueel bekijken.
* UPDATE -> een entry updaten.
* DELETE -> een entry verijderen.

En nu om te kijken wat voor functies ik nodig heb en in hoeverre deze ondersteund zijn ga ik kijken welke javascript, html en css ik ga gebruiken voor de flows van de functies.

Aldus hieronder de javascript benodigdheden en oplossingen op knelpunten:
> JAVASCRIPT ALGEMEEN
* querySelector wordt niet overal ondersteund. Daarom gebruik ik getElementBy...

> CREATE
* Voor de create functie heb ik een formulier nodig dit wordt overal ondersteund. 
* Als fetch api niet werkt dan worden de volgende stappen niet gedaan en wordt het formulier gewoon helemaal op de backend afgehandelt.
* In dit formulier zitten velden met types. Input types word niet overal ondersteund. Gelukkig is er nog een client sided validation handler en nog uiteindelijk nog een validation op de node backend.
* Een javascript validatie de types nogmaals checken. De datatypes die voorkomen in dit project zijn strings en ints. parseInt wordt overal ondersteund om strings te valideren gebruik ik RegExp dit wordt ook overal ondersteund.

> READ
* Voor de READ functie heb ik de fetch api nodig als deze niet werkt dan is er een knop die een html met alle entries er al in returned.
* Voor de select functie heb ik de fetch api nodig als deze niet werkt dan zit de gegevens om naar een individuele entry te gaan in de eerder beschreven pagina in de entry verstopt, zodat je direct een entry pagina kan opvragen van de server.

> UPDATE
* Voor de Update functie heb ik een formulier nodig dit wordt overal ondersteund.
* Als fetch api niet werkt dan worden de volgende stappen niet gedaan en wordt het formulier gewoon helemaal op de backend afgehandelt.
* In dit formulier zitten velden met types. Input types word niet overal ondersteund. Gelukkig is er nog een client sided validation handler en nog uiteindelijk nog een validation op de node backend.
* Een javascript validatie de types nogmaals checken. De datatypes die voorkomen in dit project zijn strings en ints. parseInt wordt overal ondersteund om strings te valideren gebruik ik RegExp dit wordt ook overal ondersteund.

> DELETE
* Voor de DELETE functie heb ik de fetch api nodig als deze niet werkt dan is er een formulier die een delete http request stuurt met een id.
* Alert voor een confirmation popup box wordt overal ondersteund.

Hieronder zijn de CSS benodigdheden en de oplossingen daar waar knelpunten ontstaan door onvolledige ondersteuning.
> STYLING
* Voor het maken van layouts heb ik flex nodig. Dit wordt niet overal ondersteund. Om dit op te lossen maak ik gebruik van float en inline-block.
* Voor het maken van layouts heb ik grid nodig. Dit wordt niet overal ondersteund. Om dit op telossen maak ik gebruik van float en inline-block.
* De rest wordt allemaal ondersteund.

Hieronder zijn de HTML benodigdheden en oplossingen daar waar knelpunten ontstaan door onvolledige ondersteuning.
> MARKUP
* Alle tags worden in principe ondersteund zodat ze nog wel bruikbaar zijn, alleen zijn bepaalde accessibility waardes geassocieert per html tag niet in elke browser ondersteund.
