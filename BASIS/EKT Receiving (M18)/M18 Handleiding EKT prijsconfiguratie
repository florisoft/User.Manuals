<img src="../../fslogo.png">

# Florisoft Handleiding EKT-prijsconfiguratie (M18)

Met de prijsconfiguratie bepaalt u hoe Florisoft de inkoopprijs, partijprijs en pre-inkoopprijs van ingelezen EKT-partijen opbouwt. U kiest een basisprijs en voegt de gewenste opslagen en afronding toe.

U vindt hierin de werking van alle 27 prijsconfiguratiestappen en voorbeelden om ze te combineren.

## Inhoudsopgave

[1. Prijsconfiguratie instellen](#1-prijsconfiguratie-instellen)  
[2. Zo wordt de prijs opgebouwd](#2-zo-wordt-de-prijs-opgebouwd)  
[3. Overzicht van de prijsconfiguratiestappen](#3-overzicht-van-de-prijsconfiguratiestappen)  
[4. Uitleg per prijsconfiguratiestap](#4-uitleg-per-prijsconfiguratiestap)  
[5. Handelingen aan de juiste prijs koppelen](#5-handelingen-aan-de-juiste-prijs-koppelen)  
[6. Voorbeelden van configuraties](#6-voorbeelden-van-configuraties)  
[7. Automatische opslagen](#7-automatische-opslagen)  
[8. Belangrijke aandachtspunten](#8-belangrijke-aandachtspunten)  
[9. Uw inrichting controleren](#9-uw-inrichting-controleren)  

<details><summary><b>Klik hier voor de afzonderlijke prijsconfiguratiestappen</b></summary>

[Berekende inkprijs1 (standaard)](#berekende-inkprijs1-standaard)  
[Berekende inkprijs2 (standaard)](#berekende-inkprijs2-standaard)  
[Veiling percentage](#veiling-percentage)  
[Veiling opslagbedrag](#veiling-opslagbedrag)  
[Bron inkprijs1](#bron-inkprijs1)  
[PRI+INV waarde](#priinv-waarde)  
[Leverancier inkoopstaffel](#leverancier-inkoopstaffel)  
[Leverancier verkoopstaffel](#leverancier-verkoopstaffel)  
[Leverancier artikelgroep inkoop staffel](#leverancier-artikelgroep-inkoop-staffel)  
[Prijsconfiguratie van de leverancier](#prijsconfiguratie-van-de-leverancier)  
[FS+RETAILPRS waarde](#fsretailprs-waarde)  
[ALF+IKPR waarde](#alfikpr-waarde)  
[PRI+INV inclusief prijs](#priinv-inclusief-prijs)  
[MOA+146](#moa146)  
[Koper EAN - Partij bedrag opslag](#koper-ean---partij-bedrag-opslag)  
[Koper EAN - Partij percentage opslag](#koper-ean---partij-percentage-opslag)  
[Eenmalig fust-bedrag in de steelprijs opslag](#eenmalig-fust-bedrag-in-de-steelprijs-opslag)  
[Prijsgroepen berekenen](#prijsgroepen-berekenen)  
[Fusthuur steelprijs opslag](#fusthuur-steelprijs-opslag)  
[Omhoog afronden](#omhoog-afronden)  
[Veiling artikelgroep opslag](#veiling-artikelgroep-opslag)  
[Fusthuur steelprijs opslag met omhoog afronden](#fusthuur-steelprijs-opslag-met-omhoog-afronden)  
[Toeslag rekenen voor spoed Ekt](#toeslag-rekenen-voor-spoed-ekt)  
[Veiling opslagbedrag 2](#veiling-opslagbedrag-2)  
[Handling opslag](#handling-opslag)  
[Volume steel opslag](#volume-steel-opslag)  
[Standaard opslag](#standaard-opslag)  

</details>

## 1. Prijsconfiguratie instellen

### Instellen bij een veiling

|Stap|Uitleg|
|:-:|:--|
|**1**|Open de betreffende veiling via **Constanten → Locaties → Veilingen**.|
|**2**|Ga naar **EKT instellingen → Prijzen**.|
|**3**|Controleer de gekozen gebruiker. De instellingen moeten horen bij de gebruiker die de berichten inleest, bijvoorbeeld de timergebruiker.|
|**4**|Kies de inkoop-, verkoop- of pre-inkoopprijsconfiguratie.|
|**5**|Voeg de gewenste stappen in rekenvolgorde toe. Verwijder standaardstappen als u de daarin opgenomen prijsberekening niet wilt overnemen.|
|**6**|Sla de configuratie en de instellingen op.|

### Instellen bij een plaatnummer

|Stap|Uitleg|
|:-:|:--|
|**1**|Open het betreffende plaatnummer bij de constanten.|
|**2**|Ga naar de opslagen en kies de inkoop-, verkoop- of pre-inkoopprijsconfiguratie.|
|**3**|Voeg de gewenste stappen in rekenvolgorde toe.|
|**4**|Sla het plaatnummer op.|

### Welke instellingen worden gebruikt?

Een ingevulde plaatnummerconfiguratie gaat vóór de veilingconfiguratie. Dit wordt afzonderlijk bepaald voor inkoop, verkoop en pre-inkoop. De stappenlijsten worden niet samengevoegd.

Is voor een prijssoort geen plaatnummerconfiguratie ingevuld, dan gebruikt Florisoft de configuratie van de veiling.

|Prijssoort|Standaard als er bij de veiling nog niets is ingesteld|
|:--|:--|
|Inkoopprijs|Berekende inkprijs1 (standaard)|
|Partijprijs via de verkoopconfiguratie|Berekende inkprijs2 (standaard)|
|Pre-inkoopprijs|PRI+INV waarde|

**Let op:** als u een nog lege plaatnummerconfiguratie opent, ziet u een standaardstap. Door deze op te slaan maakt u een eigen plaatnummerconfiguratie. Die gaat daarna vóór de veilingconfiguratie voor die prijssoort.

## 2. Zo wordt de prijs opgebouwd

Iedere configuratie begint met een bedrag van **nul**. Florisoft voert de stappen van boven naar beneden uit. Een percentage wordt berekend over de prijs die op dat moment is opgebouwd.

De meeste stappen met een basisprijs **tellen die prijs op** bij de tussenprijs. Ze vervangen de tussenprijs dus niet. **ALF+IKPR waarde** vormt hierop een uitzondering.

### De volgorde maakt verschil

Bij een basisprijs van € 1,00, een opslag van 10% en een opslag van 2 cent:

|Volgorde|Uitkomst vóór afronding|
|:--|:--|
|Basisprijs → 10% → 2 cent|€ 1,00 → € 1,10 → € 1,12|
|Basisprijs → 2 cent → 10%|€ 1,00 → € 1,02 → € 1,122|

Voegt u twee basisprijzen van € 1,00 toe, dan staan er samen al € 2,00 vóór de volgende opslag. Kies daarom bewust welke prijs u als uitgangspunt gebruikt.

### Wat betekenen de verschillende prijzen?

|Prijs|Betekenis|
|:--|:--|
|Inkoopprijs|Het resultaat van de inkoopprijsconfiguratie.|
|Partijprijs|Het resultaat van de verkoopprijsconfiguratie. Dit is niet automatisch de uiteindelijke klantprijs op een order.|
|Pre-inkoopprijs|Een afzonderlijk berekende prijs die bij nieuwe EKT-historie wordt vastgelegd.|
|Historische inkoopprijs|Normaal de aangeleverde inkoopprijs. Deze volgt niet automatisch de verkoopprijsconfiguratie.|

In de historie worden daarnaast de definitieve inkoopprijs en partijprijs overgenomen. Bij **Inkoop wordt verkoop** wordt de historische inkoopprijs gevuld vanuit de definitieve inkoopprijs, zo nodig terugberekend van bos naar steel.

### De bestaande prijsberekening blijft van belang

Florisoft berekent vooraf al prijzen met de bestaande instellingen. Daarin kunnen bijvoorbeeld staffels, veilingopslagen, plaatnummeropslagen, artikelgroepopslagen en fustkosten zitten.

De stappen **Berekende inkprijs1 (standaard)** en **Berekende inkprijs2 (standaard)** nemen die vooraf berekende prijzen over. Een eigen stappenlijst schakelt die eerdere berekening niet uit.

Prijsgroepen en minimale-afnameprijzen kunnen ook al eerder zijn berekend. Een wijziging van de hoofdprijzen past die andere prijzen niet vanzelf allemaal aan.

### Centen, euro’s en afronding

- Bij **Veiling opslagbedrag** en **Veiling opslagbedrag 2** voert u centen in: 2 betekent € 0,02.
- Staffelbedragen, algemene plaatnummerbedragen, fustprijzen en handlingprijzen zijn eurobedragen: 0,02 betekent twee cent.
- Bij een percentage betekent 10 een opslag van 10%.
- **Omhoog afronden** rondt de tussenprijs altijd naar boven af op twee decimalen. Dat is geen gewone rekenkundige afronding.
- Controleer bij verkoop per bos de bosinhoud, kolli-inhoud en bedragen. Niet iedere berekening blijft dan vanzelf per steel werken.

## 3. Overzicht van de prijsconfiguratiestappen

Dezelfde prijsconfiguratiestappen zijn beschikbaar bij veilingen en plaatnummers. **Prijsgroepen berekenen** is alleen beschikbaar in de verkoopconfiguratie. Bij pre-inkoop kunt u **Prijsgroepen berekenen** en **Standaard opslag** niet gebruiken.

Sommige stappen hebben gegevens nodig die alleen bij bepaalde soorten leveringsberichten worden aangeleverd. Dat een stap te kiezen is, betekent dus niet dat hij bij iedere import iets toevoegt.

|Prijsconfiguratiestap|Werking in het kort|
|:--|:--|
|Berekende inkprijs1 (standaard)|Bestaande inkoopprijs optellen|
|Berekende inkprijs2 (standaard)|Bestaande verkoopprijs optellen|
|Veiling percentage|Percentage toevoegen|
|Veiling opslagbedrag|Centbedrag toevoegen|
|Bron inkprijs1|Aangeleverde inkoopprijs optellen|
|PRI+INV waarde|EKT-basisprijs optellen|
|Leverancier inkoopstaffel|Inkoopstaffel toepassen|
|Leverancier verkoopstaffel|Verkoopstaffel of leverancierspercentage toepassen|
|Leverancier artikelgroep inkoop staffel|Artikelgroepstaffel toepassen|
|Prijsconfiguratie van de leverancier|Volledige uitkomst van een gekoppelde prijsconfiguratie optellen|
|FS+RETAILPRS waarde|Retailprijs optellen|
|ALF+IKPR waarde|Tussenprijs vervangen als de ALF-prijs aanwezig is|
|PRI+INV inclusief prijs|Inclusiefprijs of gewone EKT-prijs optellen|
|MOA+146|Bedrag uit een leveringsbericht optellen|
|Koper EAN - Partij bedrag opslag|Bedrag uit de koper-EAN-instellingen toevoegen|
|Koper EAN - Partij percentage opslag|Percentage uit de koper-EAN-instellingen toevoegen|
|Eenmalig fust-bedrag in de steelprijs opslag|Eenmalige fustkosten verdelen over de inhoud|
|Prijsgroepen berekenen|Prijsgroepen bijwerken|
|Fusthuur steelprijs opslag|Fusthuur verdelen over de inhoud|
|Omhoog afronden|Tussenprijs naar boven afronden op twee decimalen|
|Veiling artikelgroep opslag|Artikel- of artikelgroepopslag verwerken|
|Fusthuur steelprijs opslag met omhoog afronden|Huuropslag naar boven afronden en toevoegen|
|Toeslag rekenen voor spoed Ekt|Spoedbedrag verdelen over het aantal|
|Veiling opslagbedrag 2|Tweede centbedrag toevoegen|
|Handling opslag|Handlingbedragen toevoegen|
|Volume steel opslag|Volumebedrag delen door het partijvolume|
|Standaard opslag|Algemene plaatnummeropslag als terugval toepassen|

## 4. Uitleg per prijsconfiguratiestap

### Berekende inkprijs1 (standaard)

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de inkoopprijs op die Florisoft vooraf met de bestaande instellingen heeft berekend.|
|**Gebruik**|Kies deze stap om de bestaande inkoopberekening te behouden. In die prijs kunnen bijvoorbeeld al een inkoopstaffel, inhoudopslag of overgenomen bestelprijzen zitten.|
|**Voorbeeld**|Een vooraf berekende inkoopprijs van € 0,52 geeft vanaf nul een prijs van € 0,52.|
|**Let op**|Deze stap gebruikt niet de nieuwe uitkomst van uw eigen inkoopprijsconfiguratie. Ook in de verkoopconfiguratie gebruikt hij de vooraf berekende inkoopprijs. Neem hem bij voorkeur als eerste en enige basisprijs op.|

### Berekende inkprijs2 (standaard)

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de verkoopprijs op die Florisoft vooraf met de bestaande instellingen heeft berekend.|
|**Gebruik**|Kies deze stap als u de bestaande verkoopberekening wilt behouden, inclusief de daarin al verwerkte kosten en opslagen.|
|**Voorbeeld**|De bestaande berekening levert € 1,12 op. Met alleen deze stap blijft de partijprijs € 1,12.|
|**Let op**|Voegt u hierna dezelfde veilingopslagen opnieuw toe, dan kunnen ze dubbel worden berekend. Deze stap begint dus niet bij een kale EKT-prijs.|

### Veiling percentage

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Verhoogt de opgebouwde prijs met het veilingpercentage.|
|**Gebruik**|Vul bij de EKT-prijsinstellingen van de veiling het gewenste percentage in. Gebruik deze stap na een basisprijs.|
|**Voorbeeld**|Een prijs van € 1,00 met 10% opslag wordt € 1,10.|
|**Let op**|Ook in een plaatnummerconfiguratie gebruikt deze stap het percentage van de veiling. Een afwijkend percentage bij de koper kan voorgaan. Een percentage over nul levert geen opslag op.|

### Veiling opslagbedrag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt het eerste opslagbedrag van de veiling in centen op bij de opgebouwde prijs.|
|**Gebruik**|Vul het gewenste aantal centen in bij de EKT-prijsinstellingen van de veiling. Een invoer van 2 betekent twee cent.|
|**Voorbeeld**|Een prijs van € 1,00 met 2 cent opslag wordt € 1,02.|
|**Let op**|Ook in een plaatnummerconfiguratie komt het bedrag uit de veilinginstellingen. Het kan al in de bestaande verkoopberekening verwerkt zijn. Controleer daarom dubbele toepassing bij gebruik van Berekende inkprijs2 (standaard).|

### Bron inkprijs1

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de afzonderlijk door de afzender aangeleverde inkoopprijs op.|
|**Gebruik**|Gebruik deze stap wanneer de afzender naast de gewone EKT-prijs ook deze inkoopprijs aanlevert. Bij EKT wordt de prijs met de toepasselijke inkoopvalutakoers omgerekend.|
|**Voorbeeld**|Een aangeleverde inkoopprijs van € 0,48 geeft vanaf nul € 0,48.|
|**Let op**|Ontbreekt deze specifieke inkoopprijs, dan voegt de stap niets toe. Hij neemt niet automatisch de gewone EKT-prijs over. Controleer daarom welke prijzen de afzender meestuurt.|

### PRI+INV waarde

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de gewone basisprijs uit het EKT-bericht op.|
|**Gebruik**|Kies deze stap wanneer u de prijs wilt opbouwen vanaf de aangeleverde EKT-basisprijs. Een eventueel afzonderlijk meegestuurde inclusiefprijs wordt hierbij niet gebruikt.|
|**Voorbeeld**|Een EKT-basisprijs van € 0,50 geeft vanaf nul € 0,50.|
|**Let op**|Deze prijs is niet automatisch gelijk aan een overgenomen bestelprijs. Bij andere soorten leveringsberichten is deze bron niet altijd beschikbaar. Gebruik de stap alleen als de betreffende import de basisprijs aanlevert.|

### Leverancier inkoopstaffel

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Past de inkoopstaffel van de leverancier van de partij toe op de opgebouwde prijs.|
|**Gebruik**|Selecteer de gewenste inkoopstaffel bij de leverancier. Richt daarin de prijsgrenzen, percentages en eventuele bedragen in.|
|**Voorbeeld**|Een prijs van € 1,00 met 10% en € 0,02 opslag wordt € 1,12, afgezien van eventuele tussentijdse afronding.|
|**Let op**|Plaats eerst een basisprijs. De prijs vóór deze stap bepaalt welke staffelregel wordt gebruikt. Wordt geen regel gevonden, dan wordt niets toegevoegd. Controleer ook prijzen rond de staffelgrenzen.|

### Leverancier verkoopstaffel

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Past de verkoopstaffel van de leverancier van de partij toe op de opgebouwde prijs.|
|**Gebruik**|Selecteer de gewenste Verkoop staffel bij de leverancier. De gevonden staffelregel bepaalt het opslagpercentage en het eventuele opslagbedrag.|
|**Voorbeeld**|Een prijs van € 0,50 met 10% opslag wordt € 0,55.|
|**Let op**|Is geen verkoopstaffel gekozen, dan kan het percentage Verkoopopslag van de leverancier worden gebruikt. Is wel een staffel gekozen maar wordt geen regel gevonden, dan wordt dat percentage niet alsnog toegepast. Zie hoofdstuk 6 voor het gebruik van de inkoopprijs als basis.|

### Leverancier artikelgroep inkoop staffel

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Past de inkoopstaffel van de artikelgroep van het partijartikel toe.|
|**Gebruik**|Schakel bij de leverancier het gebruik van de artikelgroep-inkoopstaffel in en selecteer de gewenste staffel bij de artikelgroep.|
|**Voorbeeld**|Een prijs van € 1,00 met 5% en € 0,01 opslag wordt € 1,06.|
|**Let op**|Deze stap verschilt van Veiling artikelgroep opslag. De artikelgroep, de toestemming bij de leverancier en een passende staffelregel moeten aanwezig zijn. Anders wordt niets toegevoegd.|

### Prijsconfiguratie van de leverancier

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Voert de prijsconfiguratie uit van de debiteur die bij de leverancier voor de inclusiefprijs is ingesteld. De volledige uitkomst wordt opgeteld.|
|**Gebruik**|Koppel de gewenste prijsconfiguratiedebiteur aan de leverancier en richt diens voorraadprijsconfiguratie in. Die configuratie bepaalt zelf van welke prijs zij uitgaat.|
|**Voorbeeld**|De gekoppelde configuratie geeft € 1,10 terug. Vanaf nul wordt de prijs € 1,10. Als al € 1,00 was opgebouwd, wordt het € 2,10.|
|**Let op**|Dit is geen eenvoudige percentageopslag over de tussenprijs. De gekoppelde configuratie gebruikt ook niet automatisch de zojuist via de inkoopconfiguratie berekende inkoopprijs.|

### FS+RETAILPRS waarde

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de door de afzender aangeleverde retailprijs op.|
|**Gebruik**|Gebruik deze stap alleen als de afzender de bij deze stap behorende retailprijs meestuurt.|
|**Voorbeeld**|Een aangeleverde retailprijs van € 0,90 geeft vanaf nul € 0,90.|
|**Let op**|Dit is niet de standaardprijs van het artikel. Het afzonderlijk overnemen van een retailprijs bij de partij is een andere functie. Deze bron is niet bij ieder soort leveringsbericht beschikbaar. Controleer ook de valuta-afspraken met de afzender.|

### ALF+IKPR waarde

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Vervangt de gehele opgebouwde prijs door de aangeleverde ALF-inkoopprijs, als deze niet nul is.|
|**Gebruik**|Gebruik deze stap wanneer de afzender deze prijs aanlevert. Plaats opslagen die over de ALF-prijs moeten gelden erna.|
|**Voorbeeld**|Een tussenprijs van € 0,55 met een ALF-prijs van € 0,48 wordt € 0,48. Ontbreekt de ALF-prijs, dan blijft € 0,55 staan.|
|**Let op**|Bij een gevulde ALF-prijs vervallen de eerder opgebouwde prijs en opslagen. Controleer bij een onduidelijke vermelding in het prijzenlog ook de uiteindelijke partijprijs.|

### PRI+INV inclusief prijs

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de meegestuurde inclusiefprijs op. Ontbreekt die prijs of is die nul, dan gebruikt de stap de gewone EKT-basisprijs.|
|**Gebruik**|Kies deze stap wanneer de afzender naast de basisprijs een inclusiefprijs meestuurt. De stap kiest die prijs zelf; een aparte keuze om inclusiefprijzen te gebruiken is hiervoor niet nodig.|
|**Voorbeeld**|Bij een basisprijs van € 0,50 en een inclusiefprijs van € 0,504 wordt € 0,504 gebruikt. Ontbreekt de inclusiefprijs, dan wordt € 0,50 gebruikt, vóór eventuele afronding.|
|**Let op**|De stap berekent niet zelf de veilingkosten: hij gebruikt het aangeleverde bedrag. Bij andere soorten leveringsberichten kunnen deze prijzen ontbreken. Controleer de beschikbaarheid bij de gebruikte import.|

### MOA+146

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt het voor deze stap aangeleverde bedrag op. De stap deelt het bedrag niet zelf door het aantal stelen.|
|**Gebruik**|Deze stap is bedoeld voor bepaalde bemiddelings- en leveringsberichten. Controleer vooraf of de betreffende import de juiste prijs per eenheid aanlevert.|
|**Voorbeeld**|Een aangeleverd bedrag van € 0,48 geeft vanaf nul € 0,48.|
|**Let op**|Bij het gewone inlezen van EKT-berichten krijgt deze stap geen waarde en voegt hij niets toe. Dat u hem kunt kiezen, betekent niet dat hij bij iedere import bruikbaar is.|

### Koper EAN - Partij bedrag opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt het opslagbedrag uit de koper-EAN-instellingen op bij de opgebouwde prijs.|
|**Gebruik**|Richt het bedrag in bij de koper-EAN-voorraadkoppeling. Controleer of de gebruikte leveringsimport deze instelling verwerkt. Het bedrag is in euro’s, niet in centen.|
|**Voorbeeld**|Een prijs van € 1,00 plus € 0,03 wordt € 1,03.|
|**Let op**|Het gewone inlezen van EKT-berichten gebruikt deze bron niet. Alleen het invullen van de koper-EAN-instelling is daar dus niet voldoende. Gebruik deze stap niet als algemene veiling- of plaatnummeropslag.|

### Koper EAN - Partij percentage opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Verhoogt de opgebouwde prijs met het percentage uit de koper-EAN-instellingen.|
|**Gebruik**|Richt het percentage in bij de koper-EAN-voorraadkoppeling. Controleer of de gebruikte leveringsimport deze instelling verwerkt. Een invoer van 10 betekent 10%.|
|**Voorbeeld**|Een prijs van € 1,00 met 10% opslag wordt € 1,10.|
|**Let op**|Het gewone inlezen van EKT-berichten gebruikt deze bron niet. Deze stap voegt daar dus niets toe. Plaats de stap na een basisprijs.|

### Eenmalig fust-bedrag in de steelprijs opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Verdeelt de kosten van eenmalig fust over de inhoud en telt die opslag op. Ook daarvoor ingerichte eenmalige onderdelen van combifust kunnen worden meegenomen.|
|**Gebruik**|Zorg dat de partij het juiste fust en een positieve inhoud heeft. Vul de prijs van het eenmalige fust in bij de fustinstellingen. Het opnemen van deze stap schakelt deze berekening in.|
|**Voorbeeld**|Een fustprijs van € 1,00 met een inhoud van 50 geeft € 0,02 opslag. Bij een inhoud van 200 is dat € 0,005 vóór de toegepaste afronding.|
|**Let op**|Dit gebruikt de prijs van het eenmalige fust en is geen vrij bedrag per blik. De berekening kent eigen afrondingsregels. Laat de verdere verwerking controleren als u deze stap uitsluitend in de inkoopconfiguratie gebruikt.|

### Prijsgroepen berekenen

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Berekent de prijsgroepen met de prijs die tot dit punt in de verkoopconfiguratie is opgebouwd. De tussenprijs zelf wordt door deze stap niet verhoogd.|
|**Gebruik**|Gebruik deze stap in de verkoopconfiguratie. Richt de prijsgroepen en eventuele fustkosten bij de voorraad in.|
|**Voorbeeld**|Bij een opgebouwde prijs van € 1,10 worden de prijsgroepen op dat moment berekend volgens de voorraadinstellingen.|
|**Let op**|Plaats deze stap na de opslagen die in de prijsgroepen moeten worden verwerkt. Latere opslagen werken niet automatisch door. Reeds uit EKT of bestellijst overgenomen prijsgroepen kunnen volgens de bestaande instellingen behouden blijven.|

### Fusthuur steelprijs opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Deelt de fusthuur door de inhoud van de partij en telt de afgeronde opslag op.|
|**Gebruik**|Vul de huurprijs bij het gebruikte fust in en controleer dat de partij een juiste, positieve inhoud heeft.|
|**Voorbeeld**|Een fusthuur van € 1,00 bij een inhoud van 50 geeft € 0,02 opslag per inhoudseenheid.|
|**Let op**|De stap controleert niet of de huur al in de prijs verwerkt is. Voorkom dubbele toepassing, ook bij een aangeleverde inclusiefprijs. Florisoft markeert toegepaste huur als verwerkt in de steelprijs. Gebruik geen nul-inhoud.|

### Omhoog afronden

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Rondt de opgebouwde prijs naar boven af op twee decimalen.|
|**Gebruik**|Plaats deze stap op het gewenste afrondingsmoment, meestal na alle prijsopslagen.|
|**Voorbeeld**|€ 0,381 wordt € 0,39. € 0,380 blijft € 0,38.|
|**Let op**|Dit is geen gewone rekenkundige afronding: daarbij zou € 0,381 op € 0,38 uitkomen. De stap rondt de totale tussenprijs af, niet alleen de laatste opslag. Latere stappen kunnen opnieuw extra decimalen veroorzaken.|

### Veiling artikelgroep opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Verwerkt een passende artikel- of artikelgroepopslag aan de hand van de sorteringen en inhoud van de partij.|
|**Gebruik**|Stel bij de veiling de artikelgroep-opslaggroep in en richt de bijbehorende opslagregels in. Daarbij kunnen artikel, artikelgroep, sorteringen, bosinhoud en kolli-inhoud bepalend zijn.|
|**Voorbeeld**|De bedoelde opbouw bij € 1,00 met 10% en € 0,02 opslag is € 1,12.|
|**Let op**|Controleer deze stap zorgvuldig in combinatie met eerdere en volgende stappen. De prijsopbouw en het prijzenlog kunnen hierbij afwijken. Laat een afwijkende uitkomst controleren voordat u de inrichting voor de dagelijkse verwerking gebruikt.|

### Fusthuur steelprijs opslag met omhoog afronden

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Deelt de fusthuur door de partij-inhoud, rondt die opslag naar boven af en telt hem op.|
|**Gebruik**|Vul de huurprijs bij het gebruikte fust in en controleer de partij-inhoud. Het aantal decimalen van Florisoft bepaalt hoe de huuropslag wordt afgerond.|
|**Voorbeeld**|Bij twee decimalen wordt € 1,00 gedeeld door 200 afgerond op € 0,01 opslag. Bij drie decimalen blijft de opslag € 0,005.|
|**Let op**|Deze stap rondt de huuropslag af. Omhoog afronden rondt juist de totale tussenprijs op twee decimalen af. Ook hier moet de inhoud positief zijn en moet u dubbele verwerking van huur voorkomen.|

### Toeslag rekenen voor spoed Ekt

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Verdeelt het ingestelde spoedbedrag over het totale aantal van de partij en telt de opslag per stuk op.|
|**Gebruik**|Vul het spoedbedrag in bij de EKT-prijsinstellingen van de veiling. Het bericht moet ook als spoed worden herkend.|
|**Voorbeeld**|Een spoedbedrag van € 2,00 bij 100 stuks geeft € 0,02 opslag per stuk.|
|**Let op**|Zonder spoedindicatie wordt niets toegevoegd. Het bedrag is in euro’s, niet in centen. Deze instelling staat los van een eventuele bestaande spoedheffing op het plaatnummer.|

### Veiling opslagbedrag 2

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt het tweede opslagbedrag van de veiling in centen op.|
|**Gebruik**|Vul Prijsopslag cent 2 bij de EKT-prijsinstellingen van de veiling in. U kunt hierbij ook een deel van een cent invoeren.|
|**Voorbeeld**|Een invoer van 2,5 cent geeft € 0,025 opslag, vóór verdere afronding.|
|**Let op**|Dit tweede bedrag wordt bij EKT via deze configuratiestap toegepast. Het wordt niet vooraf automatisch in de bestaande EKT-prijsberekening verwerkt. Ook bij een plaatnummerconfiguratie blijft de bron de veilinginstelling.|

### Handling opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Telt de positieve bedragen van passende veilinghandelingen en artikelgroephandelingen op. Er wordt niet gedeeld door inhoud of aantal.|
|**Gebruik**|Koppel de gewenste handelingen aan de veiling of aan een artikelgroepopslag. Vul bij iedere handeling de prijs in en kies voor welke prijssoort deze geldt.|
|**Voorbeeld**|Twee passende handelingen van € 0,01 en € 0,02 verhogen € 1,00 naar € 1,03.|
|**Let op**|De gekozen prijssoort moet passen bij de inkoop-, verkoop- of pre-inkoopconfiguratie. Standaard betekent hier geen toepassing. Een passende artikelopslag kan voorgaan op artikelgroephandelingen. Dezelfde configuratiestap nogmaals opnemen kan opnieuw kosten toevoegen.|

### Volume steel opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Deelt het volumebedrag van het plaatnummer door het volume van de partij en telt de uitkomst op.|
|**Gebruik**|Vul het volumebedrag bij het plaatnummer in en zorg dat het partijvolume wordt berekend of ingelezen. Beide waarden moeten positief zijn en de partij moet aan een plaatnummer gekoppeld zijn.|
|**Voorbeeld**|Een bedrag van € 0,10 en een volumegetal van 2 geeft € 0,05 opslag.|
|**Let op**|Het volumegetal is niet automatisch de inhoud van een fust. Dit is dus geen algemene bedrag-per-blik-stap. Als de opslag niet kan worden berekend, kan Standaard opslag daarna als terugval dienen.|

### Standaard opslag

|Onderdeel|Uitleg|
|:--|:--|
|**Werking**|Past de algemene plaatnummeropslag toe als terugval wanneer de eerdere volumeopslag niet kon worden berekend. Eerst wordt het percentage toegepast, daarna het eurobedrag.|
|**Gebruik**|Schakel de terugval voor volumeopslag op het plaatnummer in. Laat het negeren van opslagen uit en vul de algemene opslag in. Plaats Volume steel opslag vóór Standaard opslag.|
|**Voorbeeld**|Een basisprijs van € 1,00 met ontbrekend volume, 10% en € 0,02 standaardopslag wordt € 1,12. Als volumeopslag wel mogelijk is, wordt de standaardopslag niet toegevoegd.|
|**Let op**|Deze stap werkt alleen met de terugvalinstelling en een eerder overgeslagen volumeopslag. Hij wordt maximaal eenmaal per configuratie toegepast en is niet beschikbaar voor pre-inkoop. Hij gebruikt de algemene plaatnummeropslag, niet de bloem-, plant- of veilingopslag.|

## 5. Handelingen aan de juiste prijs koppelen

Voor het toepassen van een handeling zijn twee keuzes nodig: neem **Handling opslag** op in de gewenste configuratie en geef bij de gekoppelde handeling aan voor welke prijssoort deze geldt.

|Keuze bij de handeling|Waar het bedrag wordt toegevoegd|
|:--|:--|
|Standaard|Nergens via deze stap|
|Inkoopprijs|Alleen in de inkoopconfiguratie|
|Preinkoopprijs|Alleen in de pre-inkoopconfiguratie|
|Preinkoopprijs + Inkoopprijs|In beide genoemde configuraties|
|Verkoopprijs|Alleen in de verkoopconfiguratie|
|Preinkoopprijs + Inkoopprijs + Verkoopprijs|In alle drie de configuraties|
|Inkoopprijs + Verkoopprijs|In beide hoofdprijzen|

Bij artikelgroephandelingen kan een passende opslag voor het afzonderlijke artikel voorgaan. Florisoft zoekt niet alsnog de artikelgroephandelingen op alleen omdat die artikelopslag zelf geen handelingen heeft. Controleer daarom welke opslag bij het artikel wordt gekozen.

## 6. Voorbeelden van configuraties

### EKT-basisprijs met veilingopslagen

Gebruik deze volgorde:

|Stap|Prijsconfiguratiestap|
|:-:|:--|
|**1**|PRI+INV waarde|
|**2**|Veiling percentage|
|**3**|Veiling opslagbedrag|
|**4**|Eventueel Omhoog afronden|

Neem **Berekende inkprijs2 (standaard)** niet daarnaast op als u alleen deze opbouw wilt. Daarmee zou de bestaande verkoopberekening worden toegevoegd. Controleer ook de prijsgroepen en minimale-afnameprijzen.

### Inkoopprijs plus verkoopstaffel van de leverancier

Als u wilt uitgaan van de vooraf berekende inkoopprijs:

|Stap|Prijsconfiguratiestap|
|:-:|:--|
|**1**|Berekende inkprijs1 (standaard)|
|**2**|Leverancier verkoopstaffel|
|**3**|Eventueel Omhoog afronden|

Selecteer de gewenste verkoopstaffel bij de leverancier van de partij.

**Let op:** deze combinatie gebruikt niet automatisch het resultaat van een eigen inkoopprijsconfiguratie. Daarvoor is geen afzonderlijke stap beschikbaar. Bij een eenvoudige opbouw kunt u dezelfde basisprijs- en opslagstappen in de verkoopconfiguratie herhalen en de verkoopstaffel erachter plaatsen.

|Configuratie|Voorbeeld van de volgorde|
|:--|:--|
|Inkoop|PRI+INV waarde → Veiling opslagbedrag|
|Verkoop|PRI+INV waarde → Veiling opslagbedrag → Leverancier verkoopstaffel|

Houd de bron en afrondingsmomenten gelijk. Dit is een herhaalde berekening: bij wijzigingen moet u beide configuraties bijhouden. Laat complexere combinaties met prijsgroepen of gekoppelde prijsconfiguraties apart controleren.

### Inclusiefprijs met eenmalige fustkosten

Gebruik **PRI+INV inclusief prijs → Eenmalig fust-bedrag in de steelprijs opslag**, als de eenmalige fustkosten nog niet in de aangeleverde inclusiefprijs zitten.

De opslag volgt de prijs van het eenmalige fust. Wilt u een los logistiek bedrag van bijvoorbeeld € 1,00 per blik, onafhankelijk van de werkelijke fustprijs, dan is daarvoor geen algemene vrije bedrag-per-fust-stap beschikbaar.

### Volumeopslag met standaardopslag als terugval

Gebruik **PRI+INV inclusief prijs → Volume steel opslag → Standaard opslag**.

Vul bij het plaatnummer zowel het volumebedrag als de gewenste algemene opslag in. Schakel de terugval voor volumeopslag in. Florisoft gebruikt de volumeopslag als die kan worden berekend; anders kan de algemene plaatnummeropslag worden toegepast.

### Prijsgroepen laten aansluiten

Plaats **Prijsgroepen berekenen** na de prijsopslagen die in de prijsgroepen moeten worden verwerkt. Wilt u ook de afronding meenemen, plaats **Omhoog afronden** ervoor.

Controleer of al overgenomen prijsgroepen behouden moeten blijven. Minimale-afnameprijzen worden met deze stap niet automatisch opnieuw berekend.

## 7. Automatische opslagen

Het eerste opslagpercentage en eerste centbedrag van de veiling kunnen al in de bestaande prijsberekening worden toegepast. Dit hangt onder andere af van het gebruik van een prijsstaffel en of de combinatie met andere opslagen is toegestaan.

Gebruikt u **Berekende inkprijs2 (standaard)**, dan kunnen die opslagen dus al in de overgenomen prijs zitten. Alleen een opslagstap weglaten is dan niet voldoende om die kosten uit de prijs te halen.

Bij een plaatnummer kan de bestaande berekening andere opslagen gebruiken:

|Situatie|Gevolg voor de basisopslagen van de bestaande berekening|
|:--|:--|
|Opslagen negeren staat aan|Het basispercentage en basisbedrag worden niet gebruikt.|
|Een passende bloem- of plantopslag is ingevuld|De combinatie van percentage en bedrag vervangt de veilingbasis.|
|Er is geen passende bloem- of plantopslag, maar wel een algemene plaatnummeropslag|De algemene combinatie vervangt de veilingbasis. Bij actieve volumeterugval kan die algemene opslag eerst worden uitgesteld.|
|Geen van deze afwijkingen geldt|De veilingbasis blijft behouden.|

**Let op:** percentage en bedrag worden als combinatie vervangen. Alleen een percentage op het plaatnummer invullen kan daardoor ook het overgenomen veilingbedrag laten vervallen.

De afzonderlijke stappen **Veiling percentage** en **Veiling opslagbedrag** blijven de veilingwaarden gebruiken. De keuze om opslagen op het plaatnummer te negeren is dus geen algemene blokkade voor alle expliciet gekozen prijsconfiguratiestappen.

Controleer bij onverwachte uitkomsten altijd de gebruiker die de berichten inleest, het gekozen plaatnummer en eventuele afwijkende koperinstellingen.

## 8. Belangrijke aandachtspunten

- **Nieuwe inkoopprijs als verkoopbasis.** Berekende inkprijs1 (standaard) gebruikt de vooraf berekende inkoopprijs. De verkoopconfiguratie volgt niet automatisch uw eigen inkoopprijsconfiguratie.
- **Beschikbaarheid van gegevens.** MOA+146 en de koper-EAN-opslagen worden bij gewone EKT-berichten niet gevuld. Andere soorten leveringsberichten kunnen juist de gewone EKT-prijzen, inclusiefprijzen, retailprijzen of ALF-prijzen missen. Controleer welke gegevens de gebruikte koppeling aanlevert.
- **Prijs en prijzenlog vergelijken.** Bij ALF-, retail- en artikelgroepstappen kan het prijzenlog afwijken of een onduidelijke omschrijving bevatten. Controleer dan ook de werkelijke partijprijs en laat verschillen beoordelen.
- **Eenmalig fust alleen bij inkoop.** Laat de verdere verwerking controleren voordat u deze stap uitsluitend in de inkoopconfiguratie gebruikt.
- **Dubbele stappen.** Veel stappen kunnen meerdere keren worden toegevoegd en rekenen dan opnieuw. Dat geldt bijvoorbeeld voor bronprijzen, handelingen en fusthuur. Standaard opslag heeft wel een beperking tot eenmaal per configuratie.
- **Andere prijzen.** Een aangepaste inkoop- of partijprijs betekent niet dat alle prijsgroepen en minimale-afnameprijzen vanzelf opnieuw zijn berekend.

## 9. Uw inrichting controleren

Een wijziging van de instellingen berekent bestaande partijen niet automatisch opnieuw. Gebruik een nieuw proefbericht om de gewenste opbouw te controleren.

|Stap|Controle|
|:-:|:--|
|**1**|Controleer de gebruiker die de berichten inleest, de veiling, het plaatnummer en de leverancier.|
|**2**|Bepaal per prijssoort of de configuratie van de veiling of van het plaatnummer wordt gebruikt.|
|**3**|Noteer de aangeleverde prijzen, valuta, inhoud, verkoopeenheid en eventueel het volume.|
|**4**|Reken de gekozen stappen in dezelfde volgorde na. Let op het verschil tussen centen, eurobedragen en percentages.|
|**5**|Lees een nieuw proefbericht in en controleer de inkoopprijs, partijprijs, prijsgroepen en minimale-afnameprijzen.|
|**6**|Controleer de historische inkoopprijs apart. Die is niet zonder meer gelijk aan de prijs uit de verkoopconfiguratie.|
|**7**|Controleer bij staffels ook prijzen rond een grens, bij fust verschillende inhoudsaantallen, bij volume een gevuld en ontbrekend volume en bij spoed een regulier en spoedbericht.|
|**8**|Vergelijk het prijzenlog met de uiteindelijke prijzen. Laat onverklaarbare verschillen controleren voordat u de inrichting dagelijks gebruikt.|

De voorbeelden gaan uit van de genoemde bedragen en voorwaarden. Het aantal decimalen, de verkoopeenheid en andere instellingen kunnen de uiteindelijke uitkomst beïnvloeden.
