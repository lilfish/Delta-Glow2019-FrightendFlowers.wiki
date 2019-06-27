# Hardware Design
## Inleiding
Met de aansturing van hangende ledstrips die reageren op meerdere afstandssensoren hebben we te maken met een relatief complex probleem. Dat komt omdat:
* De ledstrips moeten in de lucht, aan de bloempotten hangen
* Vanaf elke pot moeten pulsen kunnen komen die van pot naar pot doorreizen
* De communicatie in de strip gaat maar een kant op: een pot kan niet de strips links en rechts van zich aansturen.

Ik heb daar de volgende oplossing voor bedacht. De opstelling wordt opgedeeld in losse delen; frame parts. Elk ‘part’ van een Frame heeft 2 controllers:
* Motor/Sensor controller
* Led strip controller

##### motor controller
Deze controller bedient de motor. Als de sensor detecteert dat er een hand in de buurt is, laat de motor de pot schudden. Als dit schudden lang duurt, laat de motor de pot vallen. Nadat de pot gevallen is, komt deze langzaam aan weer omhoog.

##### ledstrip controller
Dit is de controller die de ledstrip bedient. Het tekenen van de pulsen die van de bloempotten af komen wordt door deze controller gedaan. Of er al dan niet een hand in de buurt is heeft dus niet alleen invloed op de motor, maar ook op de animaties op de ledstrip.

##### afstandssensor
Aan een van de twee controllers moet de afstandssensor verbonden worden. Er zijn dus twee opties.

Ten eerste zou de sensor aan de controller kunnen hangen die ook de ledstrip bedient. Het voordeel hiervan is dat de controller die de animaties regelt, zelf direct kan beslissen of er een nieuwe puls moet komen vanuit de betreffende bloempot. Waar dan wel rekening mee gehouden moet worden, is timing. De puls animaties moeten zo geschreven worden dat ze non-blocking zijn. Anders krijg je dat de sensor alleen gepolled kan worden tussen animaties in. Dat gaat gegarandeerd visuele problemen opleveren. Maar zelfs als de animaties non-blocking zijn; animaties kunnen stil vallen, of langzaam gaan lopen als er (te veel) communicatie tussen sensor en controller is. Iets om in het achterhoofd te houden. De opstelling komt er dan ongeveer uit te zien zoals te zien is in de afbeelding hier onder.

![alt text](https://imgur.com/kF7Jrzo.png "Hardware Design 1")

Ten tweede zou de sensor aan de motor controller Arduino kunnen hangen. Een voordeel hiervan is dat de Arduino van de ledstrip de taak van het uitlezen van de sensor, en het bepalen wanneer welke puls moet komen, niet hoeft uit te voeren. Een nadeel is wel dat de code die de stepper bestuurt, wel blocking is. De sensor kan dus alleen uitgelezen worden als de motor niet aan het bewegen is. Of dat een probleem is, zou uit testen moeten blijken.

![alt text](https://imgur.com/UEsCoaS.png "Hardware Design 2")

#### communicatie binnen een frame: twee opties 
Een los frame bestaat uit 5 onderdelen (6 als je de motor zelf ook meetelt), en deze onderdelen moeten onderling kunnen communiceren. Er zijn wat verschillen tussen de twee mogelijke ontwerpen, die belangrijk zijn voor de keuze van het ontwerp.

Van boven naar beneden: Bovenaan het frame hangt een stepper motor, met daaraan een L289N H-brug. Deze H-brug maakt het bedienen van de motor mogelijk. Deze controller heeft een aantal states. De eerste state is ‘rustig’. De pot beweegt niet/nauwelijks. Dan een aantal states waarin de pot ‘onrustig’ is. De pot beweegt, steeds angstiger. De intensiteit van de trilling moet nader bepaald worden, maar deze state kan in intensiteit variëren. Ten slotte is er de ‘out’ state, waarin de pot omlaag valt. De pot blijft een tijdje omlaag hangen, totdat deze langzaam weer omhoog gaat en tot leven komt. De pot is dan weer in de ‘rustig’ state. Dit is voor beide ontwerpen hetzelfde.

Daarnaast heeft een frame ook een ledstrip controller. Deze heeft dezelfde drie states: In de ‘rustig’ state komen er weinig en rustige pulsen van de pot af. De pulsen die van andere planten afkomen worden normaal doorgegeven. In de ‘onrustig’ state gaan deze pulsen steeds sneller, en worden ze steeds intenser. De pulsen van de andere planten worden minder goed doorgegeven. Totdat de pot in de ‘out’ state beland. Dan geeft de pot helemaal geen pulsen meer door. Dit duurt totdat de pot langzaam weer tot leven is gekomen, en weer in de ‘rustig’ state beland. Ook dit is voor beide ontwerpen hetzelfde.

Er zit ook een afstandssensor op het frame; onder de pot om precies te zijn. Deze sensor meet de afstand van de potten tot de mensen. Als er geen mensen in de buurt zijn is er niets aan de hand, en blijft het systeem in de state ‘rustig’. Als er mensen in de buurt komen, wordt het systeem steeds ‘onrustig’-er. Als er te lang mensen te dichtbij zijn geweest, beland het systeem in de ‘onrustig’ state. Er wordt dan niet meer gekeken naar de input van de sensor. Dit is voor beide ontwerpen hetzelfde.

Dan nu de verschillen tussen de ontwerpen. In het eerste ontwerp is de distance sensor verbonden met de controller voor de ledstrip. Dit betekend, voor dit ontwerp, dat de controller voor de ledstrip niet alleen verantwoordelijk is voor het bedienen van de strip. De controller is ook verantwoordelijk voor het uitlezen van de distance sensor, om deze waardes vervolgens ook te analyseren. Vervolgens stuurt deze controller naar de motor controller of de pot al dan niet moet gaan trillen. Daarnaast moet deze controller dan ook de potten naast zich in gaan lichten over de pulsen; hierover dadelijk meer. Deze serial communicatie zal de animaties blokkeren.

In het tweede ontwerp heeft de motor controller de verantwoordelijkheid van het uitlezen en verwerken van de sensor data. Ook zal deze controller met de naburige frames moeten communiceren. Nadeel hier is dat de controller de pot niet kan bewegen als dit gebeurt. Welke van de twee ontwerpen het beste werkt, zal in de praktijk moeten blijken.

#### communicatie tussen frames: een modulair systeem
Ik heb nu omschreven hoe een frame eruit zou kunnen zien, maar hoe komt dat nou samen met andere frames? Er is een groot obstakel dat komt kijken bij het opschalen van de installatie, en dat is de communicatie tussen de frames. 

Ten eerste kan de data in een ledstrip maar een kant op. Laten we zeggen óf naar links óf naar rechts. Als een frame alleen de strip die rechts van zich hangt kan bedienen, zouden pulsen die naar links moeten niet getoond kunnen worden. Daar heb ik de volgende oplossing voor bedacht.

Alle frames hebben aan hun linker- en rechterkant een serial RX en TX (en ground) lopen. Deze lijnen worden gebruikt door de frames om te vertellen aan de naburige frames of er pulsen komen, welke kant ze opgaan, en hoe intens ze zijn. De naburige frames kunnen de animaties dan tekenen op hun eigen ledstrips, zodat het lijkt alsof de puls op natuurlijke wijze doorloopt.

Er moet dan goed op timing gelet worden om te voorkomen dat pulsen asynchroon gaan lopen; denk aan het nemen van een hoge baudrate, en kijken wat een geschikte offset zou zijn om de buurman in te lichten (als ik tegen mijn buur zeg dat hij moet gaan pulsen, vanaf welke pixel moet ik dat dan zeggen om het geheel zo synchroon mogelijk te laten lopen).
Een groot voordeel van dit systeem is dat het volledig modulair is; of er nou 4 of 40000 frames op een rij staan, de pulsen zullen op deze manier altijd doorgegeven worden. Als er een frame volgens deze methode gemaakt wordt, is het vanaf dan alleen productiewerk. Dezelfde software en hetzelfde hardware ontwerp kan gebruikt blijven worden.

#### communicatie/protocol
Om de communicatie tussen de hardwareonderdelen mogelijk te maken heb ik een protocol ontwerp gemaakt.

Ik heb het hardware ontwerp voorzien van een aantal nummers. Per cijfer ga ik zeggen wat de communicatie is die er verloopt.

De verschillen tussen de twee hardware ontwerpen beschrijf ik naderhand

![alt text](https://imgur.com/JRzVyCI.png "Communication Design")

1. ##### Ledstrip Data
De ledstrip data is de lijn die de pixels op de strip aanstuurt. Deze is verbonden met de ledstrip controller op beide ontwerpen. De ledstrip (niet de animaties) die hieraan hangt gaat maar een richting op, links of rechts. De andere kant wordt bestuurt door het naburige frame.

2. ##### Sensor Data
Dit is een analoge datalijn. De reden dat voor analoog gekozen is, is in het kader van snelheid. Serial zou een grotere vertraging opleveren. De sensor leest de afstand tussen de bezoekers en de pot. De sensor data wordt in dit ontwerp verwerkt door de ledstrip controller.

3. ##### Communicatie tussen de twee Arduino’s
De communicatie tussen de twee Arduino's heeft twee belangrijke functies. Van beneden naar boven, wordt gezegd hoe dichtbij een hand is, en of de motor moet gaan schudden. Ook wordt doorgegeven of de volgende pot/frame moet gaan pulsen, want de communicatie tussen losse frames verloopt via de bovenste Arduino’s.
Van boven naar beneden wordt doorgegeven of de onderste Arduino moet pulsen, naar aanleiding van signalen van het andere buurframe. Het tegenovergestelde van het verhaal met de pulsen van beneden naar boven.

4. ##### Communicatie van frame naar frame
Deze communicatie is bedoelt om van frame naar frame door te geven welke pulsen waarheen moeten. Dit heeft te maken met het eenrichtingsverkeer van de data van de ledstrips.