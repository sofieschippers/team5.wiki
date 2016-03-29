
Dit was de week met de laatste actieve werkcolleges. We zijn begonnen met een college betreft oplossingen betreft UbiPsych. Hier hebben wij uit opgemaakt dat we veel meer de focus gaat moeten leggen op dat wij gaan testen deze week betreft ons concept en vervolgens puur de focus op de uitwerking gaan leggen voor de expo. Daarnaast is ligt de focus op ons proces omschrijven op ons teamblog en op deze punten reflecteren

### Analyse
Dit was onze eerste module van de week hier. We hebben besloten op basis van onze inzichten van voor onze Berlijnreis dat we 2 prototypes ontwikkelen betreft ons concept. We gaan werken met een hardslag meter en met een afstandsmeter. Wel word het uitwerken van het koffiezet apparaat lastig, de prikkel willen wij gaan simuleren door middel van een luidspreker. De reden is vooral omdat het koffiezet apparaat uit elkaar moeten halen en sensoren moeten inbouwen om het systeem werkend te maken. Betreft de tijd en kennis die wij hebben, hebben we besloten dit te simuleren betreft een geluidsprikkel. Het gemist van de geur prikkel is nog wel een puntje, want dit is een belangrijke activatie om tot rust te komen. Eventueel zouden we dit kunnen doen door een servo motor te gebruiken een koffie portje te openen. Maar dit komt op de optielijst. Voor nu is het belangrijkste stress te meten en 1 gevolg als output te genereren.

**Theorie of Mind**

Vervolgens hebben we besproken hoe het Theorie of Mind (ToM) principe ons concept kan helpen. Het ToM principe richt zich heel erg op het feit dat een apparaat uitvoerend is basis van vastgestelde data en doorgaat tot een punt bereikt is. Wij kunnen gevolgen inzien en daar keuzes op maken. Of een persoon daar anders op reageert maakt het apparaat niet uit die gaat door tot zijn doel bereikt is of onderbroken wordt. Dit kwam ook uit onze warmte test met de Arduino. Zolang er warmte is blijft het apparaat dit meten. Als de sensor eventueel zo warm word dat deze aanraakbaar is blijft deze gewoon meten, maar een mens zal er wel op reageren. Interessant voor ons is dan ook dat wij moeten opletten dat er diverse vormen van stress zijn. Iemand kan bijvoorbeeld al gestrest aan een project beginnen en dan word gelijk de koffie cyclus gestart. Er kunnen ook andere emotionele factoren meespelen dat iemand in een continu stressmoment blijft. In zo'n geval zal ons systeem in een pauzeloop blijven hangen. Uit dit idee is het van belang dat er een tijdcyclus ingebouwd word die een stresspauze pas kan activeren na een bepaalde tijd.

### Ontwerpen
In deze les zijn wij gaan praten wat wij veder gaan opleveren. We hebben ons concept hier definitief gemaakt. Wij hebben zo 2 concepten ontwikkeld die wij voor de expo gaan uitwerken en uitgedacht hoe deze systemen moeten gaan functioneren.

**Hardslagmuis**

Dit is een muis waar een hardslagsensor zit ingebouwd. Deze registreert op basis van 15 minuten wat jou basis hardslag is. Als er een piek is van een toenamen van 20% gaat deze 5 minuten meten als deze gemiddeld 10% hoger dan de basis hardslag gaat deze over in stressmodes en word er een signaal gezonden. Dit signaal word naar het koffiezet automaat gestuurd via een radiosignaal. In onze uitwerking zal de output naar de computer gaan die zegt dat het stressniveau bereikt is en vervolgens een alarm af laten gaan. Dit alarm symboliseert het gepruttel van de koffiezet apparaat.

**Afstand stoel**

Dit is een sensor op de bovenkant van de monitor die registreert wat jou afstand is betreft jou scherm. Als jij voor langere periode van minimaal een kwartier afstand meer afstand neemt van jou monitor zal het systeem dit registreren als dat jij je focus kwijt ment. Hierbij maken wij gebruik van het principe dat iemand die vooruit werkend meer aandacht heeft dan iemand die achteruit leunend weggezakt zit. Ook in dit principe gaat er via de output een signaal naar een alarm om het pruttelen van het koffiezet apparaat te symboliseren.

We hebben uiteindelijk besloten dat de hardslag sensor ons het meest nauwkeurig lijkt om te gebruiken voor ons volgende experiment en dat we hier een prototype mee gaan bouwen voor het prototype en testen morgen!

### Prototype
In de Prototyping les zijn we gaan kijken naar wat wij kunnen gaan testen om te valideren of de hardslagsensor een succes is om stress te meten. Zo hebben we een setup bedacht om in de middag te testen bij het test onderdeel.

**Games**

In dit concept wilden we kijken wat druk gevoel op iemand zijn hardslag doet. Zo hebben we iemand nodig die 2 games ombeurten speelt en gelijktijdig gekoppeld zitten aan een hardslag sensor. Eerst word er een spel patience gespeeld om in een rustige setting te kijken hoe iemand zijn hardslag/stress level is. Vervolgens gaat deze persoon Flappybird spelen, waar men veel actiever bezig is dan patience en deze data willen wij dan vergelijken. Dit willen we bij minimaal 2 personen testen om te kijken of data overeen komt.
onze verwachting is dat er bij deze spellen een verschil merkbaar zal zijn in hardslag. Dit simuleert dan het verschil als rustig werkend naar een hoger wordende druk, waardoor stress vormt.

### Testen
Tijdens het testen zijn we snel begonnen met het opbouwen van onze setup zoals we bij prototyping uitgedacht hebben. Met de hardslagsensor dicht bij de computer van de tester. Zo is sofie begonnen met een portje patience. Hier kregen we output van in de console. Cijfers lukte niet, maar we kregen wel data op basis van BPM. Vervolgens is Sofie Flappybird gaan spelen en was er duidelijk zichtbaar dat er veel meer lijntjes in de console volgde na dat Sofie enkele keren af ging en frustratie toenam.
De test hebben we herhaalt met Michiel. Het verschil was bij hem minder zichtbaar, omdat het hem minder kon schelen dat die af ging. Maar er was een marginaal verschil te zien doordat Flappybird wel meer focus vereist dan patience.

Al met al levert het verschil in druk en focus een hardslag verschil op die wij als stressniveau kunnen gebruiken als data. Wel moeten we een plan verzinnen voor de uitwerking naar een output die wij kunnen inzetten als verschil om de pauze te activeren zoals wij in ons concept omschreven hebben. Dit gaat nog wel een uitdaging worden, maar we hebben er vertrouwen in dat het ons gaat lukken dit te ontwikkelen voor de expo.

![103vq2do](https://cloud.githubusercontent.com/assets/9056333/14102082/e11f2122-f598-11e5-905d-3981fee868ba.jpg)
![ih1izs73](https://cloud.githubusercontent.com/assets/9056333/14102084/e13f8106-f598-11e5-949c-3938203fe227.jpg)
![kcflkizn](https://cloud.githubusercontent.com/assets/9056333/14102089/e1499f2e-f598-11e5-84fe-063cef61ed44.jpg)
![pnjmfttu](https://cloud.githubusercontent.com/assets/9056333/14102087/e1461200-f598-11e5-9d07-6341ac7fdf92.jpg)
![rst9ulpx](https://cloud.githubusercontent.com/assets/9056333/14102088/e1465756-f598-11e5-9323-26b6ba628298.jpg)
![szcktozk](https://cloud.githubusercontent.com/assets/9056333/14102086/e1454e60-f598-11e5-9a25-e4f898d94956.jpg)
![urrx_xiu](https://cloud.githubusercontent.com/assets/9056333/14102085/e1422c30-f598-11e5-90e8-9b5db6ede318.jpg)
![0uome1l4](https://cloud.githubusercontent.com/assets/9056333/14102090/e1529f84-f598-11e5-9eaa-dd760e1945a2.jpg)
