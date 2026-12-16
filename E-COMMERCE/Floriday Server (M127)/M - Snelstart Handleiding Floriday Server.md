<img src="../../fslogo.png" alt="Florisoft-logo">

# Florisoft snelstart handleiding Floriday server

Met deze snelstart controleert u de weg van bestelpartij naar Floriday-catalogus en vervolgens naar verkoopaanbod. Voor de basisinrichting en alle aanvullende opties gebruikt u de [volledige serverhandleiding](M%20-%20Handleiding%20Server.md).

> **Vooraf:** de Floriday-leverancier, de Floriday-debiteur, de API-koppeling en de benodigde bestellijsten en voorraden moeten zijn ingericht. Begin bij voorkeur met één volledig ingevulde partij. Beschikbaarheid van aanvullende opties hangt af van uw Florisoft-versie.

## Stap 1: kies hoe u de catalogus vult

De catalogus bevat de productgegevens (**trade-items**). Voorraad, prijs en beschikbaarheid worden daarna als verkoopaanbod verwerkt.

|Waar staan uw productgegevens?|Werkwijze|
|:--|:--|
|In een bestellijst|Onderhoud de bestelpartijen rechtstreeks in die lijst. Ga door met stap 2.|
|Op voorraadpartijen|Selecteer de partijen in de voorraad en kies **Selectie overnemen als assortiment in de bestellijst**. Kies de doelbestellijst en controleer de bestelpartijen en hun koppeling.|
|Op voorraadpartijen die regelmatig veranderen|Laat op de voorraadkaart onder **Bestellijst** de Floriday-doelbestellijst en **Update Floriday assortiment** instellen. Laat de timer **Floriday voorraad naar bestellijst actualiseren** uitvoeren vóór de Floriday-synchronisatie.|
|Al in de Floriday-catalogus|Laat de omgekeerde inleesroute inrichten. Zie [Bestaande Floriday-catalogus inlezen](M%20-%20Handleiding%20Server.md#bestaande-floriday-catalogus-inlezen); dit is geen upload uit de bestellijst.|

De Floriday-timer kan ontbrekende kwaliteitscode, inhoud bos, herkomstland en belading aanvullen als dat is ingericht. Dit geldt niet voor de handmatige overnamefunctie. Zie [de timerinstellingen](M%20-%20Handleiding%20Server.md#floriday-assortiment-automatisch-actualiseren).

## Stap 2: controleer de bestelpartij en toegang

1. Controleer of de partij in de bedoelde bestellijst staat.
2. Zet de bestellijst open via **Internet toegang → Deze bestellijst staat open op de webshop** en controleer **Openingstijden webshop**.
3. Geef de bestellijst vrij bij de Floriday-debiteur onder **Internet → Internet toegang → Toegankelijke bestellijsten**.
4. Controleer de **S-vink** en of de partij voor deze debiteur zichtbaar is.
5. Controleer de leverancierscode. Als **Aanbod leveranciers** bij de Floriday-leverancier leeg is, wordt alleen de code van de koppelingsleverancier gebruikt. Als hier codes staan, moeten alle gewenste codes in die lijst staan, inclusief de eigen koppelingsleverancier als die mee moet.
6. Log met de Floriday-debiteur in op uw eigen webshop en controleer of u de bestelpartij ziet. Zichtbaarheid alleen is nog geen garantie dat de partij geldig is voor Floriday.

<details><summary><b>Voorbeeld verplichte sorteringen</b></summary><img src="Floriday Server/Snelstart NL/1.png" alt="Verplichte sorteringskenmerken bij het assortiment"></details>

Controleer vervolgens:

|Gegevens|Controle|
|:--|:--|
|Artikel|Geldige productcode, juiste productsoort en omschrijving.|
|Foto|Aanwezig en bruikbaar voor upload.|
|Sorteringen|Vereiste codes én waarden op de juiste posities; controleer artikel of artikelgroep.|
|Kwaliteit en herkomst|Kwaliteitscode, bijvoorbeeld A1 als dat klopt, en het juiste land van herkomst.|
|Fust en bos|Juiste VBN-fustcode, inhoud fust en voor bloemen inhoud bos.|
|Belading|Inhoud plaat en inhoud kar als **stuks**, passend bij het fust.|

**Voorbeeld:** 80 stuks per fust, 400 stuks per plaat en 1.200 stuks per kar betekent 5 fusten per laag en 3 lagen per kar. Vul dus niet 5 en 3 in bij inhoud plaat en inhoud kar.

## Stap 3: synchroniseer en controleer de catalogus

1. Controleer bij de Floriday-leverancier of **Activeren voor voorraadkoppeling** aanstaat en de webservicegegevens juist zijn.
2. Start **Partijen inlezen**.
3. Controleer het artikel in de Floriday-catalogus.
4. Ontbreekt het artikel? Open bij de leverancier **Open Webservice Logs** en zoek op het bestelpartijnummer en het synchronisatietijdstip. Herstel de gemelde oorzaak.

<details><summary><b>Voorbeeld synchronisatie vanuit de leverancier</b></summary><img src="Floriday Server/Snelstart NL/5.png" alt="Floriday-leverancier met de synchronisatie-instellingen"></details>

> **Een Floriday-GUID is geen uploadbevestiging.** Controleer ook het log en het artikel op Floriday. Een mislukte upload of update kan de markering **Floriday tradeitem geblokkeerd** aanzetten. Herstel eerst de oorzaak, haal daarna de blokkering weg en synchroniseer opnieuw.

## Stap 4: publiceer het verkoopaanbod

1. Controleer of de voorraad voor de webshop openstaat en voor de Floriday-debiteur is vrijgegeven via **Toegankelijke voorraden**.
2. Controleer op de voorraadpartij het **bestelpartijnummer**, of bij de Floriday-timerroute het afzonderlijke **Floriday-bestelpartijnummer**. Als dit laatste nummer is gevuld, gebruikt de koppeling het met voorrang. Het nummer moet verwijzen naar het juiste gepubliceerde catalogusartikel.
3. Werkt u vanuit de bestellijst, dan kunt u partijen met **Bestellingen overhevelen naar de voorraad** in de voorraad aanmaken. Controleer daarna de gekoppelde partij en de werkelijk beschikbare aantallen. Afhankelijk van de inrichting worden ook verdelingen aangemaakt; die beïnvloeden het vrije aantal. Laat bij een onverwacht aantal de overhevelinstellingen controleren.
4. Controleer leveranciersselectie, prijs, beschikbaar aantal en aanbodperiode. Kies bij de leverancier het juiste Floriday-warehouse. Houd de **Binnenkomende voorraad** als aparte back-upvoorraad.
5. Voer **Partijen inlezen** uit en controleer nu ook het verkoopaanbod op Floriday.

## Stap 5: geef wijzigingen aan bestaande artikelen door

1. Laat bij de leverancier onder **Webservice → Webservice Specifiek** de optie **Catalogus artikelen op Floriday bijwerken** controleren.
2. Zet op de gewijzigde bestelpartij **Update Floriday trade item** aan als dit nog niet is gebeurd. Controleer of **Floriday tradeitem geblokkeerd** uitstaat.
3. Wilt u een gewijzigde foto doorgeven, dan is daarnaast **Ook foto's bijwerken** nodig.
4. Synchroniseer en controleer het resultaat. Bij een geslaagde artikelupdate gaat de markering **Update Floriday trade item** weer uit.

De optie **Supplylines aanmaken als Catalogus prijzen** gaat over prijs en beschikbaarheid uit de voorraad. Daarmee wordt een ontbrekend catalogusartikel niet aangemaakt.

**Na de eerste verkoop** controleert u de verdeling op de voorraadpartij, de debiteur en het resterende vrije aantal. Zie [Verwerking van binnenkomende Floriday-kopen](M%20-%20Handleiding%20Server.md#verwerking-van-binnenkomende-floriday-kopen).

## Troubleshooting

|Waar stopt het proces?|Eerst controleren|
|:--|:--|
|Geen bestelpartij in de lijst|Vulroute, doelbestellijst, timer en meldingen over overgeslagen voorraadpartijen.|
|Wel in de lijst, niet op de webshop|Toegankelijke lijsten, openingstijden, S-vink en zichtbaarheidsinstellingen van de debiteur.|
|Wel zichtbaar, niet in de catalogus|Leveranciersselectie, verplichte gegevens, leverancierslog en uploadblokkering.|
|Bestaand artikel of foto verandert niet|Update-opties bij de leverancier én de markering op de bestelpartij.|
|Wel catalogus, geen verkoopaanbod|Gebruikt bestelpartijnummer, toegankelijke voorraad, leveranciersselectie, warehouse, prijs, aantal en periode.|
|Kopen komen op de Floriday-debiteur binnen|Laat de GLN-/veilingkoperkoppeling naar de juiste debiteur controleren. Zie [Koppelen van veilingkopers aan debiteuren](M%20-%20Handleiding%20Server.md#koppelen-van-veilingkopers-aan-debiteuren).|

**Reset Floriday GUIDs** is geen standaard herstelstap. De reset verwijdert alleen de lokale koppeling; bestaand aanbod op Floriday blijft bestaan en kan opnieuw aanmaken blokkeren. Gebruik dit uitsluitend na controle en afstemming. Zie [de volledige herstelprocedure](M%20-%20Handleiding%20Server.md#partijen-nogmaals-uploaden-naar-floriday).

Blijft het probleem bestaan, geef support dan het bestelpartijnummer, de gekozen vulroute, het synchronisatietijdstip en de relevante foutmelding door.
