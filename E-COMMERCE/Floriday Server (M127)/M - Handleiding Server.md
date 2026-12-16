<img src="../../fslogo.png">

# Handleiding Floriday Server

Met Floriday Server richt u de koppeling met de kwekeromgeving van Floriday in. Deze handleiding beschrijft de basisinrichting, de manieren om de catalogus te vullen en de controles wanneer artikelen of aanbod ontbreken.

De beschreven aanvullende opties zijn afhankelijk van uw Florisoft-versie. Laat ontbrekende instellingen door uw beheerder of Florisoft controleren.

## Inhoudsopgave

- [Catalogus en verkoopaanbod](#catalogus-en-verkoopaanbod)
- [Kiezen hoe u de catalogus vult](#kiezen-hoe-u-de-catalogus-vult)
- [Aanmaken van een bestellijst](#aanmaken-van-een-bestellijst)
- [Catalogus vullen vanuit de bestellijst](#catalogus-vullen-vanuit-de-bestellijst)
- [Assortiment overnemen vanuit de voorraad](#assortiment-overnemen-vanuit-de-voorraad)
- [Floriday-assortiment automatisch actualiseren](#floriday-assortiment-automatisch-actualiseren)
- [Bestaande Floriday-catalogus inlezen](#bestaande-floriday-catalogus-inlezen)
- [Aanmaken van een voorraad](#aanmaken-van-een-voorraad)
- [Aanmaken van een debiteur](#aanmaken-van-een-debiteur)
- [Instellen van een debiteur](#instellen-van-een-debiteur)
- [Aanmaken van een leverancier](#aanmaken-van-een-leverancier)
- [Aanmaken van een back-up voorraad](#aanmaken-van-een-back-up-voorraad)
- [Koppelen van veilingkopers aan debiteuren](#koppelen-van-veilingkopers-aan-debiteuren)
- [Verwerking van binnenkomende Floriday-kopen](#verwerking-van-binnenkomende-floriday-kopen)
- [Verplichte waarde voor bestelpartijen](#verplichte-waarde-voor-bestelpartijen)
- [Aanvragen API-key](#aanvragen-api-key)
- [Synchroniseren en wijzigingen doorgeven](#synchroniseren-en-wijzigingen-doorgeven)
- [Problemen met de catalogus oplossen](#problemen-met-de-catalogus-oplossen)
- [Partijen nogmaals uploaden naar Floriday](#partijen-nogmaals-uploaden-naar-floriday)

## Catalogus en verkoopaanbod

De synchronisatie bestaat uit twee onderdelen. Controleer ze afzonderlijk:

|Onderdeel|Bron in Florisoft|Resultaat op Floriday|
|:--|:--|:--|
|**Catalogus**|Bestelpartijen uit bestellijsten die voor de Floriday-debiteur toegankelijk zijn.|Catalogusartikelen, ook **trade-items** genoemd, met productkenmerken, foto en belading.|
|**Verkoopaanbod**|Voorraadpartijen die voor dezelfde debiteur toegankelijk zijn en aan een catalogusartikel gekoppeld zijn.|Beschikbare aantallen, prijzen en aanbodperiode voor kopers.|

**Een artikel in de catalogus betekent dus nog niet dat het te koop staat.** Een voorraadpartij met prijs en aantal kan omgekeerd pas worden aangeboden wanneer het bijbehorende catalogusartikel bestaat.

Bij de gewone koppeling verwijst het **bestelpartijnummer** op de voorraadpartij naar de bestelpartij. Bij het automatisch actualiseren van Floriday-assortiment kan daarnaast een afzonderlijk **Floriday-bestelpartijnummer** worden gevuld. Wanneer dit laatste nummer is gevuld, gebruikt de Floriday-koppeling dit met voorrang. Alleen hetzelfde artikelnummer of dezelfde omschrijving is geen koppeling.

## Kiezen hoe u de catalogus vult

|Uw werkwijze|Te gebruiken route|Aandachtspunt|
|:--|:--|:--|
|U onderhoudt een vast assortiment in een bestellijst.|[Catalogus vullen vanuit de bestellijst](#catalogus-vullen-vanuit-de-bestellijst).|De bestellijst en iedere te publiceren partij moeten toegankelijk en volledig zijn.|
|De juiste productgegevens staan al op voorraadpartijen.|[Assortiment overnemen vanuit de voorraad](#assortiment-overnemen-vanuit-de-voorraad).|Controleer de doelbestellijst en de ontstane koppeling.|
|Uw assortiment moet regelmatig vanuit de voorraad worden aangevuld.|[Floriday-assortiment automatisch actualiseren](#floriday-assortiment-automatisch-actualiseren).|Hiervoor zijn voorraadinstellingen en een timerproces nodig; de upload naar Floriday is een volgende stap.|
|De catalogus wordt al in Floriday onderhouden en moet in Florisoft beschikbaar komen.|[Bestaande Floriday-catalogus inlezen](#bestaande-floriday-catalogus-inlezen).|Dit is de omgekeerde richting. Bestaande bestelpartijen worden hiermee niet bijgewerkt.|

Gebruikt u Floriday uitsluitend voor **Connect-afrekening**? Daarvoor bestaat een aparte route met een doelbestellijst en een template voor ontbrekende gegevens. Zie [Floriday Connect transactions](M127%20-%20Floriday%20Connect%20transactions%20NL.md). De Connect-template vult niet automatisch alle ontbrekende gegevens aan bij de gewone catalogusupload.


## Aanmaken van een bestellijst

De bestellijst vormt de bron voor de catalogus op Floriday. U kunt een bestaande lijst gebruiken of een aparte Floriday-bestellijst aanmaken. Voorraad kan vanuit deze bestellijst ontstaan door overhevelen, maar u kunt ook vanuit bestaande voorraad assortiment in de bestellijst aanmaken. Kies de route die bij uw werkwijze past.

*Volg de onderstaande stappen om een bestellijst in te stellen:*

|Stap|Uitleg|
|:--|:--|
|**1**|Open uw constantenscherm en navigeer naar het volgende pad:<br>**Locaties→Bestellijsten→Bestellijsten**<Br>Open vervolgens een bestellijst of maak er indien nodig een aan met de + knop.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/1.png"></details>|
|**2**|In de bestellijstkaart navigeert u naar het volgende pad:<br>**Internet toegang**.|
|**3**|Zet hier de instelling "**Deze bestellijst staat open op de webshop**" aan door een vinkje te plaatsen.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/1.png"></details>|
|**4**|Zorg er voor dat de instelling **Openingstijden webshop** een passende openingstijd heeft zoals *Altijd open 99*.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/2.png"></details>|

## Catalogus vullen vanuit de bestellijst

Voer deze stappen uit nadat de bestellijst, de Floriday-debiteur en de Floriday-leverancier zijn ingericht.

1. Vul de gekozen bestellijst met de bestelpartijen die u op Floriday wilt publiceren. Gebruik bij voorkeur eerst één volledig ingevulde partij om de inrichting te controleren.
2. Controleer bij de bestellijst **Internet toegang → Deze bestellijst staat open op de webshop** en de **Openingstijden webshop**.
3. Open de Floriday-debiteur via **Constanten → Organen → Debiteurgegevens → Debiteuren**. Geef onder **Internet → Internet toegang → Toegankelijke bestellijsten** de juiste lijst of lijsten vrij. Alleen de lijst voor de webshop openzetten is niet voldoende.
4. Controleer of de partij actief is voor de webshop (**S-vink**) en voor deze debiteur zichtbaar is. Controleer zo nodig ook de toegangs- en zichtbaarheidsinstellingen van de partij en de lijst.
5. Controleer de leverancierscode op de partij. Als **Aanbod leveranciers** bij de Floriday-leverancier leeg is, wordt alleen de code van de koppelingsleverancier gebruikt. Als u hier codes invult, bepaalt die lijst welke codes worden meegenomen. Neem dan ook de eigen koppelingsleverancier op wanneer die partijen mee moeten.
6. Vul alle [verplichte gegevens](#verplichte-waarde-voor-bestelpartijen) in. Let vooral op foto, sorteringscodes én bijbehorende waarden, kwaliteitscode, inhoud per fust en belading.
7. Log ter controle met de Floriday-debiteur in op uw eigen webshop. Ziet u de partij daar niet, herstel dan eerst de toegang of zichtbaarheid. Controleer daarnaast de leveranciersselectie uit stap 5; die kan de selectie voor Floriday verder beperken.
8. Start bij de Floriday-leverancier **Partijen inlezen**. Controleer vervolgens het artikel in de Floriday-catalogus en de meldingen in het leverancierslog.

> **Controle:** een gevuld Floriday-GUID is op zichzelf geen bewijs van een geslaagde upload. De koppeling kan al een identificatie hebben aangemaakt voordat Floriday het artikel accepteert. Controleer ook het uploadresultaat en de catalogus op Floriday.

## Assortiment overnemen vanuit de voorraad

Als de productgegevens al op de voorraad staan, kunt u die gebruiken om bestelpartijen aan te maken.

1. Open de betreffende voorraad en selecteer de gewenste voorraadpartijen.
2. Kies **Selectie overnemen als assortiment in de bestellijst**.
3. Kies de doelbestellijst voor het Floriday-assortiment.
4. Controleer de aangemaakte of teruggevonden bestelpartijen. Of een bestaande partij wordt hergebruikt, hangt af van de ingestelde zoekwijze. Laat uw beheerder deze controleren wanneer iedere uitvoering nieuwe of onjuiste regels oplevert.
5. Controleer het **bestelpartijnummer** op de voorraadpartij. Bij deze handmatige route wordt de gewone koppeling gevuld als deze leeg is, of wanneer de voorraadinstelling voorschrijft altijd opnieuw te koppelen. Een bestaande koppeling wordt dus niet in alle gevallen vervangen.
6. Controleer zichtbaarheid en verplichte gegevens in de doelbestellijst en voer daarna **Partijen inlezen** uit bij de Floriday-leverancier.

Bij het overnemen kunnen partijen worden overgeslagen, bijvoorbeeld door instellingen voor nulpartijen, ontbrekende foto's, een minimumaantal kolli of ontbrekend land van herkomst. Controleer de getoonde meldingen als niet alle geselecteerde partijen in de bestellijst terechtkomen.

> **Let op:** de aanvullende standaardwaarden en beladingsberekening hieronder gelden voor de specifieke Floriday-timerroute. De handmatige functie vult deze niet op dezelfde manier aan.

## Floriday-assortiment automatisch actualiseren

Met het timerproces **Floriday voorraad naar bestellijst actualiseren** kunt u assortiment vanuit voorraadpartijen in een aangewezen bestellijst laten aanmaken of actualiseren.

### Voorraad en timer instellen

1. Open de voorraad via **Constanten → Locaties → Voorraden → Voorraden**.
2. Ga naar het tabblad **Bestellijst**.
3. Kies bij **Floriday** de doelbestellijst en zet **Update Floriday assortiment** aan. Beide moeten zijn ingevuld voor verwerking door deze timer.
4. Laat uw beheerder het proces **Floriday voorraad naar bestellijst actualiseren** in de timer instellen. Laat dit uitvoeren vóór de synchronisatie met de Floriday-leverancier.
5. Laat de zoekwijze voor bestaande bestelpartijen controleren. De instelling **PartijNaarBestelSeekType** bepaalt of bijvoorbeeld op bestelpartijnummer of op artikelkenmerken wordt gezocht. Een eventuele gebruikersinstelling kan de systeeminstelling vervangen.
6. Controleer na uitvoering zowel de doelbestellijst als het afzonderlijke **Floriday-bestelpartijnummer** op de voorraadpartij. Het gewone bestelpartijnummer kan daarnaast blijven bestaan.
7. Voer de [cataloguscontroles](#catalogus-vullen-vanuit-de-bestellijst) uit en start daarna de synchronisatie met Floriday.

**Deze timer vult de bestellijst; hij publiceert het resultaat niet zelf op Floriday.** De doelbestellijst moet dus nog steeds voor de Floriday-debiteur openstaan en geldige bestelpartijen bevatten.

### Ontbrekende gegevens aanvullen

Laat uw beheerder of Florisoft de volgende instellingen onder **Backoffice → Sales** controleren. Dit zijn aanvullingen voor ontbrekende waarden in de Floriday-timerroute; vul alleen productinhoudelijk juiste standaardwaarden in.

|Instelling|Werking|
|:--|:--|
|`FloridayAssortment_CreateOrderParcel_DefaultQualityCode`|Vult een lege kwaliteitscode op de bestelpartij aan.|
|`FloridayAssortment_CreateOrderParcel_DefaultBunchContent`|Vult inhoud bos aan wanneer deze nul is en de ingestelde standaard groter dan nul is.|
|`FloridayAssortment_CreateOrderParcel_DefaultCountryOfOrigin`|Vult een leeg land van herkomst op de bestelpartij aan. Een gevulde standaard voorkomt in deze route ook dat de partij uitsluitend wegens ontbrekend herkomstland wordt overgeslagen.|
|`FloridayAssortment_CreateOrderParcel_TrolleyContentCalculation`|Met **Geavanceerde Berekening** wordt een ontbrekende inhoud kar berekend uit de lengte en de inhoud per laag. Met **Geen** wordt deze extra berekening niet uitgevoerd.|

Wanneer **Inhoud plaat** nul is, probeert deze timer die te berekenen als **standaard fusten per laag van het fust × inhoud per fust**. Daarvoor moet bij het gebruikte fust een bruikbaar aantal fusten per laag zijn vastgelegd.

Bij **Geavanceerde Berekening** geldt voor een ontbrekende inhoud kar:

|Lengte van de voorraadpartij|Aantal lagen waarmee wordt gerekend|
|:--|:--|
|Kleiner dan 55|3|
|55 tot en met 120|2|
|Groter dan 120|1|

**Inhoud kar = aantal lagen × inhoud plaat.** Controleer de lengte en de werkelijke belading. Ook een ontbrekende lengte kan anders een berekening opleveren die niet bij het product past. Een foto, geldige productcode en verplichte sorteringskenmerken moeten nog steeds beschikbaar zijn.

### Bestaande regels en selecties

De algemene instellingen voor het overnemen van voorraad naar bestellijst werken ook door in deze route. Laat bij ongewenst gedrag onder andere **PartijNaarBestelExtraInfo** (extra partijgegevens overnemen), **PartijNaarBestelSelectType** (actief zetten) en **PartijNaarBestelDeselect** (niet-verwerkte regels deactiveren) controleren.

> **Let op bij meerdere bronvoorraden:** wanneer **PartijNaarBestelDeselect** actief is, kan een uitvoering andere regels in de doelbestellijst deactiveren. Laat de inrichting controleren voordat meerdere bronvoorraden dezelfde doelbestellijst actualiseren. Deze deactivering is geen opdracht om het catalogusartikel op Floriday te verwijderen.

## Bestaande Floriday-catalogus inlezen

Deze route haalt catalogusartikelen **van Floriday naar Florisoft**. Gebruik haar wanneer de catalogus al op Floriday wordt beheerd; het is geen herstelknop voor een mislukte upload uit een bestellijst.

Laat bij de Floriday-leverancier onder **Webservice → Webservice Specifiek** de volgende instellingen controleren:

1. **Kweker artikelnummer hanteren in plaats van bestel partijnr als artikelcode op Floriday**.
2. **Tradeitems inlezen van Floriday (moet in combinatie met kweker artnr hanteren)**.
3. **Tradeitems inlezen naar bestellijst**, met de gewenste doelbestellijst.

Controleer ook het ingestelde Floriday-warehouse en voer **Partijen inlezen** uit. In deze synchronisatieroute volgt het verwerken van de ingelezen trade-items na het voorraadgebonden aanbod; zonder ingesteld warehouse wordt die vervolgstap niet bereikt.

Bij de verwerking worden nieuwe bestelpartijen aangemaakt voor nog niet aanwezige leveranciersartikelcodes in die doelbestellijst. Het bijbehorende artikel moet in Florisoft bestaan; het trade-item moet een foto en een belading hebben. Verwijderde Floriday-artikelen worden overgeslagen. Bestaande bestelpartijen met dezelfde leveranciersartikelcode worden hierbij niet bijgewerkt.

Laat deze route en een eventuele uploadroute door Florisoft op elkaar afstemmen. Wijzig de keuze voor de artikelcode niet zomaar bij een bestaande koppeling: die code bepaalt mede hoe bestaande artikelen worden herkend.

## Aanmaken van een voorraad

De voorraad levert het verkoopaanbod voor kopers. De voorraadpartijen moeten voor de Floriday-debiteur toegankelijk zijn, binnen de leveranciersselectie vallen en naar een gepubliceerd catalogusartikel verwijzen. Controleer daarvoor het gewone bestelpartijnummer of, wanneer gevuld, het afzonderlijke Floriday-bestelpartijnummer. Zie [Catalogus en verkoopaanbod](#catalogus-en-verkoopaanbod).

|Stap|Uitleg|
|:--|:--|
|**1**|Open uw constantenscherm en navigeer naar het volgende pad:<br>**Locaties→Voorraden→Voorraden**<br>U kan er hier voor kiezen om een aparte voorraad aan te maken dmv. de + knop of een voorraadkaart te openen.|
|**2**|In de voorraadkaart navigeert u naar het volgende pad:<Br>**Webwinkel→(In het tabje) Algemeen**<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/3.png"></details>|
|**3**|Zet een vinkje bij de instelling **Deze voorraad staat open op de webshop**.|
|**4**|Zorg dat er bij de instelling **Openingstijden** een passende tijd staat, bijvoorbeeld *"altijd open 99"*.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/4.png"></details>|

U kunt voorraadpartijen aanmaken door bestellingen uit de bestellijst over te hevelen. Heeft u al voorraad, dan kunt u de omgekeerde route gebruiken om assortiment in de bestellijst aan te maken. Controleer in beide gevallen de koppeling, de prijs, het beschikbare aantal en de aanbodperiode.

> **Let op bij overhevelen:** afhankelijk van de inrichting worden ook verdelingen aangemaakt. Die beïnvloeden het vrije aantal. Controleer de overhevelinstellingen wanneer de partij wel in de voorraad staat, maar niet het verwachte beschikbare aantal heeft.

## Aanmaken van een debiteur

*Waarvoor dient er een aparte debiteur aangemaakt te worden voor Floriday?*

Aangezien Florisoft gebruik maakt van een interne bestellijst- en voorraadkoppeling, is het verstandig om hiervoor een aparte debiteur aan te maken. Bij deze debiteur wordt er ingesteld welke bestellijst(en) en welke voor(r)a(a)d(en) er gebruikt worden om aanbod van aan te maken op Floriday

|:bulb:|Gebruik een debiteurnummer of debiteurnaam waarin Floriday verwerkt is, zodat deze debiteur snel gevonden kan worden indien er iets gewijzigd dient te worden. Bijv. als debiteurnummer: FLDAY|
|:--|:--|

### Instellen van een debiteur

*Volg de onderstaande stappen om een debiteur in te stellen*:

|Stap|Uitleg|
|:--|:--|
|**1**|Open uw constantenscherm en navigeer naar het volgende pad:<Br>**Organen→Debiteurgegevens→Debiteuren**<br>*Open een debiteur of maak deze aan dmv. de + knop.*<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/5.png"></details>|
|**2**|In de debiteurkaart navigeert u naar het volgende pad:<br>**Internet→Internet toegang**<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/6.png"></details>|
|**3**|Klik op de knop **Toegankelijke bestellijsten** en zorg er voor dat deze debiteur rechten heeft op de eerder ingestelde bestellijst.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/6.png"></details>|
|**4**|Klik op de knop **Toegankelijke voorraden**, zorg er voor dat deze debiteur rechten heeft op de eerder ingestelde voorraad.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/6.png"></details>|
|**5**|Vul vervolgens een wachtwoord in het veld **Password voor klant**.|
|**6**|Controleer dat **Deze klant heeft toegang tot internet** en **Deze klant mag ophalen via de webservice koppelingen** aanstaan.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/6.png"></details>|
|**7**|Zet tenslotte ook nog een vinkje bij de instelling: **Deze klant mag inloggen in Florishop**.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/6.png"></details>|

|:bulb:| Het aanbod wat op Floriday komt kan gecontroleerd worden door in te loggen op de eigen webshop. De partijen in de bestellijsten en voorraden die beschikbaar zijn worden met Floriday gesynchroniseerd.|
|:--|:--|

## Aanmaken van een leverancier

Bij de leverancier wordt de koppeling met Floriday vast gelegd. Hiervoor kan worden gekozen om een nieuwe leverancier voor aan te maken, of een bestaande te hergebruiken.

|:bulb:| Normaliter bevatten de bestelpartijen als de voorraadpartijen de eigen leverancierscode van de kweker, enkel partijen met een overeenkomende leverancierscode worden gesynchroniseerd*|
|:--|:--|

|:bulb:| *Er kan per leverancier opgegeven worden om ook bestelpartijen en voorraadpartijen van andere leverancierscodes te synchroniseren via Aanbod leveranciers. De huidige leverancier is dan het hoofdaccount.|
|:--|:--|

*Volg de onderstaande stappen om een leverancier in te stellen:*

|Stap|Uitleg|
|:-:|:--|
|**1**|Open uw constantenscherm en navigeer naar het volgende pad:<br>**Organen→Leveranciergegevens→Leveranciers**<br>Open een leverancier of maak er een aan dmv. de + knop.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/8.png"></details>|
|**2**|Navigeer in de leverancierkaart naar het volgende pad:<Br>**Webservice**<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/9.png"></details>|
|**3**|Kies in de dropdown optie **Type webservice** voor de waarde **Floriday Kweker Api_v2**.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/10.png"></details>|
|**4**|Vul in het invoerveld **URL**, uw florishop url + de waarde */floriday.asmx* (aan elkaar geschreven) in.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/10.png"></details>|
|**5**|In het veld **Userid** het debiteurnummer in die u zojuist heeft ingesteld.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/10.png"></details>|
|**6**|In het veld **Wachtwoord** vult u het wachtwoord in dat u eerder heeft ingesteld voor de Floriday gerelateerde debiteur.|
|**7**|In de dropdown **Binnenkomende voorraad** stelt u de back-up voorraad in. <br><br>:warning: : *Het kan voorkomen dat er een order binnenkomt waarvan de voorraad partij is verwijderd, dan zal deze in de ingevulde voorraad terecht komen.*<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/10.png"></details>|
|**8**|Het invoerveld **API key** voert de API sleutel in die door Floriday gegenereerd is.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/10.png"></details>|
|**9**|Kies via **Select warehouse** de juiste fysieke Floriday-locatie voor het aanbod. Dit is een Floriday-warehouse, niet de Florisoft-voorraadcode. Laat bij een onduidelijke of lege omschrijving controleren welke locatie bij uw bedrijf hoort; kies niet automatisch de bovenste regel.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/10.png"></details>|

Controleer daarnaast dat **Activeren voor voorraadkoppeling** aanstaat. Sla de gegevens op voordat u de verbinding test of partijen synchroniseert.

:gear: **Daarnaast kan u de volgende optionele waarden instellen**:

|Stap|Uitleg|
|:--|:--|
|**1**|**Prefix ordernummer:** Hier kan een voorletter/cijfer geven aan de orders die binnenkomen vanaf floriday.<br><br>:bulb: *Aangeraden wordt om deze te vullen indien er nog apart connect transacties worden gedaan vanuit Florisoft, zo loopt de handel niet door elkaar.*|
|**2**|**Aanbod leveranciers:** Laat dit leeg wanneer alleen de koppelingsleverancier wordt aangeboden. Zodra u hier codes invult, worden die codes gebruikt als selectie voor bestelpartijen en voorraadpartijen. Voeg dan ook de eigen koppelingsleverancier toe als diens partijen mee moeten. Gebruik de leverancierscodes zoals ze in Florisoft zijn vastgelegd.|

## Aanmaken van een back-up voorraad

De back-upvoorraad vangt kopen op waarvoor geen passende aangeboden voorraadpartij kan worden gevonden. Er wordt dan een partij met de koop aangemaakt. Gebruik hiervoor een aparte voorraad, zodat deze opvang gescheiden blijft van de voorraad die u zelf aanbiedt.

*Volg de onderstaande stappen om de back-up voorraden aan te maken mocht deze nog niet bestaan uw systeem:*

|Stap|Uitleg|
|:--|:--|
|**1**|In het constantenscherm navigeert u naar het pad:<br>**Locaties→Voorraden→Voorraden**<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/3.png"></details>|
|**2**|Maak hier een voorraad aan door op de + knop te drukken, in principe is dit gewoon en standaard voorraad en hoeft er niets speciaals ingesteld te worden.|
|**3**|Mocht u deze voorraad nog niet aangegeven hebben als binnenkomende voorraad ga dan terug naar [de bijhorende stap (#7)](#aanmaken-van-een-leverancier).|

## Koppelen van veilingkopers aan debiteuren

Indien er een koop ontvangen wordt van een debiteur die nog niet bekend is in het systeem van Florisoft dan zal de koop binnen komen het debiteurnummer wat gevuld is bij de Leverancier met als ordernummer het Veiling koper nummer. Dit veilingkopernummer kan opgezocht worden in de constanten en koppelen aan een bestaande debiteur. Bestaat de debiteur helemaal nog niet in Florisoft dan moet er eerst een nieuwe debiteur aanmaken die daarna gekoppeld kan worden.

Voor Floriday kan ook de logica van het verwerken van sales order van Floramondo worden gebruikt. Hiervoor moet de GLN code van de koper met veilcode 01 bestaan in de KOPERS tabel ( dus de veilkopers). Hiervoor moet bij de leverancier wel de setting **FloridayPrefixOrdernummer** gevuld zijn. Ook moet hiervoor bij de floriday debiteur een veilingcode gevuld zijn.

*U stelt dit in door de volgende stappen uit te voeren:*

**Instellen veilingkoper**

|Stap|Uitleg|
|:--|:--|
|**1**|Navigeer in het constantenscherm naar het onderstaande pad:<br>**Organen→Veilingkopers**<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/12.png"></details>|
|**2**|Mocht de betreffende koper nog niet bestaan voeg deze dan toe dmv. de + knop. Vul hier de basisgegevens met **veiling** 01 en de bijhorende **GLN code**.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/13.png"></details>|
|**3**|Vul ook het **Debnr** veld in, dit is de eindklant. Dit debiteurnummer wordt gebruikt om de verdeling op aan te maken.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/13.png"></details>|
|:bulb:|Florisoft vult de veilingkoper tabel ook middels de VBNImport via de timer.|

**Instellen debiteur**

|Stap|Uitleg|
|:-:|:--|
|**1**|Navigeer in het constantenscherm naar het pad:<br>**Organen→Debiteurgegevens→Debiteuren**<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/5.png"></details>|
|**2**|Open de Floriday debiteur en navigeer in deze debiteur kaart naar de map **Veilen**.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/14.png"></details>|
|**3**|Zet hier de **veiling** dropdown op **01**.<details><summary><b>Klik hier voor uw voorbeeld!</b></summary><img src="Floriday Server/Server NL/14.png"></details>|

## Verwerking van binnenkomende Floriday-kopen

Wanneer een koper rechtstreeks uit uw aanbod op Floriday bestelt, haalt Florisoft de verkooporder tijdens de synchronisatie op via de Floriday API. Dit hoofdstuk beschrijft directe verkopen uit uw voorraad. Contractverkopen, annuleringen en correcties vallen buiten dit hoofdstuk.

### Van koop naar verdeling

1. De koper bestelt een aantal stuks uit uw aanbod op Floriday.
2. Florisoft haalt de nieuwe verkooporders op en zoekt voor elke koop de bijbehorende voorraadpartij. Hiervoor gebruikt Florisoft de unieke identificatie van de aanbodregel op Floriday (**SupplyLineID**). Zo kan Florisoft verschillende partijen van hetzelfde artikel onderscheiden.
3. Florisoft bepaalt de debiteur en het ordernummer aan de hand van de kopersgegevens en de inrichting van de koppeling.
4. Florisoft registreert de koop als **verdeling** op de voorraadpartij. Het verkochte aantal is daarmee voor deze koper bestemd en gaat van het vrij beschikbare aantal af.
5. Florisoft werkt vervolgens het aanbod op Floriday bij op basis van de resterende beschikbaarheid.

> **Let op:** Florisoft verwerkt eerst de binnenkomende kopen en werkt daarna het aanbod bij. Hoe snel een verkoop zichtbaar is, hangt af van het ingestelde synchronisatie-interval.

### Wat gebeurt er met uw beschikbare voorraad?

Stel dat u alle vrij beschikbare stelen van één partij rozen aanbiedt op Floriday en in uw eigen webshop.

|Gebeurtenis|Vrij beschikbaar in Florisoft|
|---|---:|
|U begint met 1.000 beschikbare stelen.|1.000|
|Florisoft verwerkt een Floriday-koop van 200 stelen.|800|
|Een klant koopt 300 stelen uit dezelfde partij via uw webshop.|500|

Bij de eerstvolgende succesvolle synchronisatie na beide verkopen geeft Florisoft in dit voorbeeld 500 beschikbare stelen door aan Floriday.

### Op welke debiteur komt de koop binnen?

Als de veilingkoper correct is gekoppeld, registreert Florisoft de koop op de gekoppelde debiteur. Kan Florisoft de koper niet aan een debiteur koppelen, dan komt de koop binnen op de debiteur die bij de Floriday-leverancier is ingesteld. Het veilingkopernummer dient dan als basis voor het ordernummer.

Controleer bij een onbekende koper eerst of deze al als debiteur in Florisoft bestaat. Maak alleen een nieuwe debiteur aan als dat nodig is. Zie [Koppelen van veilingkopers aan debiteuren](#koppelen-van-veilingkopers-aan-debiteuren).

### Hoe herkent u een Floriday-order?

Bij de Floriday-leverancier kunt u onder **Webservice → Webservice Specifiek** een **Prefix ordernummer** instellen. Met bijvoorbeeld de letter **F** aan het begin van het ordernummer herkent u binnenkomende Floriday-orders. Bij het bepalen van het ordernummer kunnen ook de afleverlocatie en het levermoment een rol spelen.

### Wat als de oorspronkelijke voorraadpartij ontbreekt?

Kan Florisoft de aangeboden partij niet meer vinden, bijvoorbeeld omdat deze is verwijderd, dan maakt Florisoft met de beschikbare gegevens van Floriday een partij aan in de **Binnenkomende voorraad**. Florisoft registreert de koop op deze partij. U herkent de partij aan de opmerking **`MISSING: Partij niet gevonden`**.

> **Let op:** Controleer regelmatig de [back-upvoorraad](#aanmaken-van-een-back-up-voorraad). Controleer bij zo'n koop of u de bestelde aantallen fysiek beschikbaar hebt voordat u de levering toezegt.

### Wordt een koop bij de volgende synchronisatie opnieuw geboekt?

Florisoft bewaart na een geslaagde registratie de unieke identificatie van de verkooporder op Floriday (**SalesOrderID**). Zo herkent Florisoft een al verwerkte koop en voorkomt het bij een volgende synchronisatie dat voor dezelfde koop een tweede verdeling ontstaat.

### Hoe controleert u een binnengekomen koop?

Vergelijk het gekochte aantal op Floriday met de verdeling op de voorraadpartij in Florisoft. Controleer ook de debiteur, het ordernummer en het resterende vrije aantal.

|Wat ziet u?|Wat kunt u controleren?|
|---|---|
|De koop staat op Floriday en ontbreekt in Florisoft.|Controleer wanneer de synchronisatie voor het laatst is uitgevoerd. Open bij de leverancier **Open Webservice Logs** en zoek op het verkooporder-ID. Ontbreekt de GLN van de afleverlocatie, dan kan Florisoft de koop niet inlezen.|
|De koop staat op een andere debiteur dan verwacht.|Controleer de GLN van de koper en de koppeling van de veilingkoper aan de debiteur.|
|De koop staat in de back-upvoorraad.|Controleer of de oorspronkelijke voorraadpartij nog bestaat en of deze aan de juiste aanbodregel op Floriday is gekoppeld.|
|Het beschikbare aantal wijkt af.|Controleer de verdelingen, het vrije aantal op de partij en het tijdstip van de laatste succesvolle synchronisatie.|
|U kunt Floriday-orders moeilijk onderscheiden van andere orders.|Controleer **Prefix ordernummer** bij de Floriday-leverancier.|

## Verplichte waarde voor bestelpartijen

Controleer deze gegevens vóór het synchroniseren. Een partij kan zichtbaar zijn op de webshop en toch door de cataloguscontrole of door Floriday worden geweigerd.

|Gegeven|Wat u controleert|
|:--|:--|
|Artikel en productcode|Het artikel bestaat, heeft de juiste productsoort en een geldig veilingartikelnummer/VBN-productcode. Als het veilingartikelnummer leeg is, wordt het eigen artikelnummer als productcode gebruikt; dat moet dan zelf een geldige code zijn.|
|Partijnummer en omschrijving|De bestelpartij heeft een partijnummer en een duidelijke omschrijving.|
|Leverancier|De leverancierscode valt binnen de selectie van de Floriday-koppeling.|
|Fustcode|Het fust heeft de juiste officiële VBN-fustcode. Bij een afwijkende eigen fustcode moet de veilingfustcode correct zijn gekoppeld.|
|Inhoud fust/kolli|Het aantal stuks per fust is groter dan nul en past bij het product.|
|Inhoud bos|Voor bloemen moet deze groter dan nul zijn en bij de werkelijke bosgrootte passen.|
|Inhoud plaat/laag|Het totale aantal stuks per laag is gevuld.|
|Inhoud kar|Het totale aantal stuks per kar is gevuld.|
|Foto|Er is een bruikbare foto; controleer ook of deze bij het uploaden kan worden gelezen.|
|Kwaliteitscode|De kolom **SRT**/kwaliteitscode is gevuld met de juiste waarde, bijvoorbeeld **A1** als dat de werkelijke kwaliteit is.|
|Land van herkomst|De juiste herkomst is ingevuld en kan naar een landcode worden vertaald.|
|Verplichte sorteringskenmerken|Zowel de vereiste sorteringscode als de waarde op de juiste positie zijn ingevuld. Afhankelijk van de inrichting komen de verplichtingen uit het artikel of de artikelgroep. Alleen een ingevulde lengte is niet voldoende als die bij een verkeerde code staat.|

### Belading controleren

Verwar aantallen **stuks** niet met aantallen **fusten** of **lagen**. Voor de standaardbelading worden de aantallen als volgt vertaald:

|In Florisoft|Betekenis|Voorbeeld|
|:--|:--|:--|
|Inhoud fust|Stuks per fust|80|
|Inhoud plaat|Stuks per laag|400|
|Inhoud kar|Stuks per kar|1.200|

In dit voorbeeld bevat een laag **400 ÷ 80 = 5 fusten** en een kar **1.200 ÷ 400 = 3 lagen**. Vul hier dus niet 5 als inhoud plaat en 3 als inhoud kar in. Controleer dat de verhoudingen hele aantallen opleveren en overeenkomen met de werkelijke belading.

### Vooraf controleren met de kolom Valide tradeitem

In de bestellijst kan de kolom **Valide tradeitem** helpen bij de controle. Laat hiervoor onder **Backoffice → Sales → OrderList** de instelling `FloridaySupplier_TradeItemValidationOptions` inrichten met de gewenste controles, zoals foto, kwaliteitscode, fust, belading en verplichte sorteringen.

Zonder ingestelde controles geeft deze kolom geen geslaagde validatie. De kolom werkt met tijdelijk opgeslagen resultaten, waardoor een wijziging niet altijd direct zichtbaar is. Het is een voorcontrole; de uploadcontrole en het antwoord van Floriday blijven bepalend.

## Aanvragen API-key

De API key kan opgevraagd worden via de portal van Floriday. Deze is nodig om de connectie op te zetten tussen de Florisoft en Floriday.

*Volg hiervoor de onderstaande stappen:*

|Stap|Uitleg|
|:-:|:--|
|**1**|Log in op het platform van floriday|
|**2**|Via het menu rechts bovenin, navigeer naar “Instellingen”|
|**3**|Navigeer naar Apps & koppelingen|
|**4**|Zoek hier naar Florisoft|
|**5**|Selecteer Florisoft|
|**6**|Selecteer Applicatie toevoegen?|
|**7**|Er zal nu een API key getoond worden|

Deze API key dient gevuld te worden in Florisoft bij de leverancier die de synchronisatie zal uitvoeren.

<a id="verdere-werking"></a>

## Synchroniseren en wijzigingen doorgeven

Met **Partijen inlezen** bij de Floriday-leverancier wordt eerst het interne assortiment opgehaald en als catalogus naar Floriday verwerkt. Daarna volgt het voorraadgebonden aanbod. Voor het publiceren van dat aanbod moet een Floriday-warehouse zijn ingesteld.

### Bestaande catalogusartikelen bijwerken

Nieuwe catalogusartikelen aanmaken en bestaande artikelen bijwerken zijn afzonderlijke functies.

1. Laat bij de leverancier onder **Webservice → Webservice Specifiek** de optie **Catalogus artikelen op Floriday bijwerken** controleren. Zonder deze optie worden bestaande catalogusartikelen niet via deze route bijgewerkt.
2. Controleer bij de gewijzigde bestelpartij de kolom **Update Floriday trade item**. Ook deze markering moet aanstaan. Bij opslaan via het bestelpartij-invoerscherm wordt de markering gezet; ga bij andere wijzigingsroutes na of dat is gebeurd.
3. Wilt u ook gewijzigde foto's doorgeven, laat dan daarnaast **Ook foto's bijwerken** aanzetten. Alleen die foto-optie inschakelen is niet voldoende: ook de artikelupdate moet worden uitgevoerd.
4. Controleer of **Floriday tradeitem geblokkeerd** uitstaat en voer **Partijen inlezen** uit.
5. Controleer het resultaat op Floriday en in het log. Bij een geslaagde artikelupdate wordt **Update Floriday trade item** weer uitgezet.

De optie **Supplylines aanmaken als Catalogus prijzen** gaat over prijzen en beschikbaar aanbod uit de voorraad. Zij vervangt de stappen voor het vullen of bijwerken van de artikelcatalogus niet.

## Problemen met de catalogus oplossen

Werk met één concrete bestelpartij en noteer het partijnummer. Volg deze volgorde:

|Situatie|Controle en vervolgactie|
|:--|:--|
|De partij staat niet in de doelbestellijst.|Controleer hoe de lijst wordt gevuld: handmatig, via overnemen uit voorraad of via de Floriday-timer. Controleer doelbestellijst, timeruitvoering en meldingen over overgeslagen partijen.|
|De partij staat in de bestellijst, maar niet op de webshop voor de Floriday-debiteur.|Controleer de toegankelijke bestellijsten, openingstijden, S-vink en zichtbaarheidsinstellingen.|
|De partij is wel zichtbaar, maar wordt niet naar Floriday meegenomen.|Controleer de leverancierscode en de volledige selectie bij **Aanbod leveranciers**. Controleer ook of de juiste debiteur bij **Userid** van de leverancier staat.|
|Ophalen uit de eigen webshop mislukt.|Controleer de webservice-URL met `/floriday.asmx`, de debiteurgegevens en webservicetoegang. Bekijk het log op een verbindingsfout.|
|De partij wordt niet als catalogusartikel geaccepteerd.|Open bij de leverancier **Open Webservice Logs** en zoek op het bestelpartijnummer en de laatste synchronisatie. Herstel de genoemde ontbrekende gegevens of API-fout. Andere geldige partijen kunnen wel zijn verwerkt.|
|De fout is hersteld, maar de partij wordt nog steeds overgeslagen.|Controleer **Floriday tradeitem geblokkeerd**. Na een mislukte upload of update kan deze markering verdere automatische pogingen blokkeren. Herstel eerst de oorzaak, haal daarna de blokkering weg en zet bij een bestaand artikel ook **Update Floriday trade item** aan. Synchroniseer opnieuw.|
|Een bestaand artikel of een foto verandert niet op Floriday.|Controleer de update-instellingen bij de leverancier én **Update Floriday trade item** op de bestelpartij. Controleer het resultaat van de update in het log.|
|Er is wel een Floriday-GUID, maar u vindt geen artikel.|Controleer de juiste Floriday-omgeving, het account en het uploadresultaat. Een GUID alleen bevestigt geen geslaagde upload. Reset het niet als eerste herstelactie.|
|Het artikel staat in de catalogus, maar er is geen verkoopaanbod.|Controleer de toegang tot de voorraad, het aantal, de prijs, de aanbodperiode, het warehouse en de leveranciersselectie. Controleer vooral of het gebruikte gewone of Floriday-bestelpartijnummer naar het juiste gepubliceerde artikel verwijst.|
|Er zijn onverwacht nieuwe of verkeerde catalogusregels.|Laat de zoekwijze voor bestaande bestelpartijen, de doelbestellijst en de keuze voor kwekerartikelnummer controleren. Herhaald kopiëren of GUID's resetten verhelpt een verkeerde inrichting niet.|

Geef bij een supportvraag het bestelpartijnummer, de gekozen vulroute, het synchronisatietijdstip en de relevante foutmelding door. Deel geen API-sleutel of wachtwoord.

<a id="partijen-nogmaals-uploaden-naar-floriday-nadat-je-ze-daar-hebt-verwijderd"></a>

## Partijen nogmaals uploaden naar Floriday

**Reset Floriday GUIDs** is bedoeld voor gecontroleerd herstel, bijvoorbeeld nadat een artikel daadwerkelijk op Floriday is verwijderd. Gebruik dit niet als algemene oplossing voor ontbrekende gegevens, een blokkering of een uitgeschakelde artikelupdate.

1. Laat eerst controleren wat de status van het artikel op Floriday is en of bestaande koppelingen of aanbod geraakt worden.
2. Herstel ontbrekende gegevens of een uploadblokkering via de bovenstaande controles. Vaak is een reset dan niet nodig.
3. Alleen wanneer opnieuw aanmaken nodig en afgestemd is, selecteert u de betreffende bestelpartijen en gebruikt u **Opties → Reset Floriday GUIDs**, als deze optie beschikbaar is.
4. Voer **Partijen inlezen** uit en controleer catalogus, log en gekoppeld voorraadaanbod.

> **Let op:** de reset wist de lokale koppeling en mediareferentie. Het bestaande artikel en aanbod op Floriday worden hiermee niet verwijderd. Een bestaand artikel met dezelfde artikelcode kan het opnieuw aanmaken blokkeren. De resetoptie is standaard verborgen en kan afhankelijk zijn van de instelling `ShowFloridayResetGuidsOption`; laat beschikbaarstelling door uw beheerder of Florisoft beoordelen.
