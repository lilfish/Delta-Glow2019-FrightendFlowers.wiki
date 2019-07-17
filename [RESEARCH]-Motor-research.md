**English summary:** The best suited motor has been researched and chosen for the Glow project. We chose the stepper motor type, for it's detailed controllability, solid state properties, and potential power.

Examples for implementing can be found in the programming section of the wiki.

**Inleiding**

Voor het project bewegende bloempotten voor Glow hebben we een systeem nodig dat bloempotten van gewicht x in de lucht kan takelen, en ze vervolgens tot een bepaalde hoogte kan laten vallen. Na het vallen wordt de pot weer omhoog getakeld.

Hier komen dus een aantal uitdagingen bij kijken/ vragen die beantwoord moeten worden:



*   Welke motor is krachtig genoeg om een pot omhoog te takelen?
*   Welke motor is snel genoeg om de juiste bewegingen over te brengen?
*   Hoe zorgen we ervoor dat de pot vanaf zijn hoogste punt omlaag kan vallen, om vervolgens weer omhoog getakeld te worden?

De hoofdvraag die hierbij hoort is:

**_“Welke motor is geschikt voor het bewegen van de flower pots in mijn project?”_**

**Beschikbare motor types**

De motoren waar ik uit kan kiezen zijn:



*   Standaard DC motoren
*   AC Stepper motoren
*   Brushless DC motoren

De standaard DC motoren zijn in gebruik het simpelst. Deze motor heeft maar twee polen. De spanning over de polen bepaald de snelheid en de polariteit de richting. Het voordeel van deze motoren is dat ze simpel zijn. 

Het nadeel hiervan is dat deze motoren standaard geen encoder hebben, en het dus vanaf de motor niet af te lezen is hoe veel rotaties deze gemaakt heeft. Dat maakt het lastig om in de gaten te houden op welke hoogte de pot hangt.

De AC stepper motoren zijn wat complexer in gebruik; je moet op het juiste moment de juiste spoelen de juiste polariteit geven, en dat is al heel wat complexer dan een normale dc motor. Een voordeel hiervan is wel dat de afstand die de motor aflegt in de gaten te houden is door het aantal stappen dat gezet wordt bij te houden. Ik weet ook niet zeker hoe ik de steppen motor echt snel zou kunnen laten draaien, al heb ik wel gezien dát het kan. De stepper motoren zijn geoptimaliseerd voor het krachtig vasthouden van een load, ten kostte van snelheidsperformance.

De brushless DC motoren lijken op AC stepper motoren qua sturing, verschillende polen die je zelf op verschillende momenten moet spannen. Alleen de DC motoren zijn een stuk minder gemakkelijk uit te lezen. De DC motoren zijn geoptimaliseerd voor snelheid, ten kostte van het krachtig vasthouden van een load.

**De vereisten voor de bewegende potten**

De vereisten zijn als volgt:



*   De motoren moeten de potten kunnen laten trillen/schudden
*   De motoren moeten de potten over een hoogte van c.a. 2 meter kunnen verplaatsen, binnen ca. 20 seconden.
*   De motoren moeten de val van de potten aan kunnen.
*   De motoren moeten nauwkeurig zijn, zodat de potten altijd op dezelfde hoogte terug kunnen komen.

**Conclusie**

De AC stepper motoren lijken als enige in staat te zijn om gedurende een lange tijdsperiode nauwkeurig genoeg te zijn om de potten op dezelfde hoogte terug te hangen: van alle type motoren zijn deze het nauwkeurigst in dat opzicht. Ik maak me alleen nog wel zorgen over de snelheid, ik weet niet zeker hoe ik de stepper motoren snel genoeg kan gaan laten roteren. Dat ga ik in de praktijk onderzoeken. Daarna kan ik een definitieve conclusie trekken.

_“Stepper Motor” ([https://reprap.org/wiki/Stepper_motor](https://reprap.org/wiki/Stepper_motor)) _januari 2018