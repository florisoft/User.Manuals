<img src="../../fslogo.png" alt="Florisoft-logo">

# Florisoft Handleiding Bestellijstkoppeling Client

Met de bestellijstkoppeling haalt u als afnemer assortiment van een leverancier op en stuurt u bestellingen terug. Deze handleiding beschrijft de inrichting en het dagelijkse gebruik aan de **clientkant**, via de **Florisoft-webservice tussen twee Florisoft-systemen**. Voor Floriday en andere koppelingstypen gelden andere instellingen.

Voor de andere kant van de koppeling gebruikt u de [serverhandleiding](../Server%20Order%20List%20Component/Handleiding%20Bestellijstkoppeling%20Server%20-%20NL.md).

## Inhoudsopgave

[Voorbereiding](#voorbereiding)<br>
[Leverancier instellen](#leverancier-instellen)<br>
[Lokale bestellijst en gegevensovername](#lokale-bestellijst-en-gegevensovername)<br>
[Assortiment ophalen](#assortiment-ophalen)<br>
[Proefbestelling en ingebruikname](#proefbestelling-en-ingebruikname)<br>
[Dagelijks bestellen en versturen](#dagelijks-bestellen-en-versturen)<br>
[Automatische verwerking](#automatische-verwerking)<br>
[Eindklanten doorgeven](#eindklanten-doorgeven)<br>
[Aanvullende procesinstellingen](#aanvullende-procesinstellingen)<br>
[Problemen oplossen](#problemen-oplossen)<br>
[Dagelijkse controlelijst](#dagelijkse-controlelijst)

## Voorbereiding

U haalt als afnemer assortiment op in een lokale bestellijst en verstuurt daarop geplaatste bestellingen naar de leverancier. **Assortiment bijwerken** en **Bestellingen versturen** zijn afzonderlijke acties. De gecombineerde timer kan beide achter elkaar uitvoeren.

Laat de beheerder de clientlicentie en uw toegang tot constanten en bestellijsten controleren. De leverancier moet de serverkant hebben ingericht. Vraag de exacte webservice-URL, Userid en het wachtwoord op. Gewoonlijk is het Userid het debiteurnummer bij de leverancier; een afzonderlijke inlognaam vereist ondersteuning aan de serverkant.

Spreek lokale en externe lijstcodes, eventuele subcodes, weekdag, orderdatum, eenheden, minimale afname, prijsopbouw en eindklantdoorgifte af. De lokale lijstcode hoeft niet gelijk te zijn aan de externe code. Begin met één lijst. Schermnamen kunnen per versie verschillen.

## Leverancier instellen

|Stap|Uitleg|
|:--|:--|
|**1**|Open **Constanten → Organen → Leveranciersgegevens → Leveranciers** en open of maak de leverancier.|
|**2**|Open **Webservice → Algemeen**, kies bij **Type webservice** voor **Florisoft** en zet **Activeren voor bestellijstkoppeling** aan.|
|**3**|Vul **URL**, **Userid** en **Wachtwoord** in met de gegevens van de leverancier.|
|**4**|Sla de leverancier op en open deze opnieuw. Voer **Test Inloggen** uit. Los een eventuele inlogfout eerst op.|

**Activeren voor voorraadkoppeling** en **Binnenkomende voorraad** horen bij de voorraadkoppeling. Gebruik deze alleen als ook die werkwijze is afgesproken.

## Lokale bestellijst en gegevensovername

|Stap|Uitleg|
|:--|:--|
|**1**|Open **Constanten → Locaties → Bestellijsten → Bestellijsten** en maak of open de lokale lijst.|
|**2**|Vul **Lijstcode** en **Omschrijving** in en controleer de dag van de week. Voor automatische verwerking moet die passen bij de externe lijst.|
|**3**|Autoriseer de systeemgebruikers die met de lijst moeten werken en sla de lijst op.|
|**4**|Open bij de leverancier **Webservice → Bestellijst koppeling**. In de vernieuwde constantenindeling staat dit onder **Partijen ontvangen**. Controleer de onderstaande opties.|

|Instelling|Controle|
|:--|:--|
|**Inkoopprijzen overnemen**|Aan: gebruik de aangeleverde inkoopprijs. Uit: gebruik de aangeleverde prijs als basis voor de lokale inkoopprijs. Controleer welke informatie de leverancier levert.|
|**Verkoop Eenheid in bestellijst overnemen**|Controleer of de eenheid aansluit op de leverancier.|
|**Minimale aantallen en prijzen overnemen**|Gebruik dit bij aangeleverde minimale afnames en bijbehorende prijzen.|
|**Groepen overnemen**|Spreek de overname van artikel- en productgroepen af.|
|**Artikel importeren via Ex Artnr.**|Laat de beheerder beoordelen hoe leveranciersartikelen moeten worden gekoppeld.|
|**Markering overnemen**|Eigen markeringscodes moeten aan beide kanten dezelfde betekenis hebben.|
|**Bestelpartijen zonder foto negeren**|Als dit aanstaat, worden regels zonder foto niet verwerkt.|
|**S-Vink uit bij verwijderde bestelpartijen**|Controleer het behandelen van zichtbaarheid bij vervallen aanbod.|
|**Verwijder bestelpartijen indien niet aanwezig**|Kan lokale regels verwijderen. Laat de gevolgen eerst beoordelen.|

Laat de beheerder uw verkoopprijsberekening controleren, waaronder zo nodig **VerkPrijsLeverancierOvernemen**. Een leveranciersprijs wordt niet in iedere configuratie automatisch uw verkoopprijs.

Wilt u de lokale lijst op uw eigen webshop aanbieden? Regel afzonderlijk de webshoptoegang, openingstijden en toegankelijke debiteuren.

## Assortiment ophalen

|Stap|Uitleg|
|:--|:--|
|**1**|Open het **Bestellijst**-scherm en selecteer de bedoelde lokale lijst en eventuele sublijst.|
|**2**|Kies **Internet → [leverancier] → Assortiment bijwerken**.|
|**3**|Kies in **Bestellijst keuze** de juiste externe lijst wanneer een keuze verschijnt. Bij één beschikbare lijst kan dit automatisch verlopen.|
|**4**|Controleer code en omschrijving en bevestig dat de actie op de juiste actieve lokale lijst wordt uitgevoerd.|
|**5**|Laat de verwerking afronden. Beantwoord de eventuele vraag om veil- en productgroepen te herindelen als u die indeling wilt bijwerken.|
|**6**|Controleer artikel, omschrijving, kenmerken, prijs, eenheid, inhoud kolli, minimale afname en zichtbaarheid.|
|**7**|Open in de constanten bij de lokale bestellijst **Relaties**. Controleer leverancier, lokale en externe lijstcode, subcodes en **Update Tijd**.|

Handmatig ophalen maakt ontbrekende relaties tussen lokale en externe lijsten aan. Zet **Timer Active** uitsluitend aan voor relaties die automatisch verwerkt mogen worden.

Met **BestellijstSyncZelfKiezen** kunnen **Assortiment bijwerken met keuze** en **Bestaand assortiment bijwerken** beschikbaar zijn. Kies met de eerste actie de gewenste regels; gebruik de tweede om het bestaande assortiment bij te werken. Een weekdagfilter kan de lijstkeuze beperken.

## Proefbestelling en ingebruikname

Spreek vooraf een proef af: versturen maakt bestellingen aan of werkt deze bij in het leverancierssysteem.

|Stap|Uitleg|
|:--|:--|
|**1**|Haal assortiment op en plaats één kleine proefbestelling op een herkenbare bestelpartij.|
|**2**|Controleer debiteur, aantal, stuks of kolli, verkoopeenheid en orderdatum.|
|**3**|Kies **Internet → [leverancier] → Bestellingen versturen**. Controleer de externe lijst en de bevestiging van de actieve lokale lijst.|
|**4**|Lees het resultaat en controleer fouten per order. Laat de leverancier lijst, klant, datum, aantal, eenheid en prijs controleren.|
|**5**|Controleer bijvoorbeeld dat 2 kolli van 20 stuks als 2 kolli / 40 stuks worden verwerkt met de afgesproken prijsbasis.|
|**6**|Test bij eindklantdoorgifte één bekende eindklant. Spreek ook de wijzigings- en annuleringsprocedure af en controleer deze.|
|**7**|Activeer automatische verwerking pas nadat ophalen, versturen en ontvangst correct zijn gecontroleerd.|

## Dagelijks bestellen en versturen

|Stap|Uitleg|
|:--|:--|
|**1**|Open de juiste lokale lijst en sublijst. Controleer datum of periode en leverancier.|
|**2**|Werk het assortiment bij of controleer de automatische update. Bekijk nieuwe, gewijzigde, verdwenen of gedeactiveerde regels, prijzen en eenheden.|
|**3**|Voer bestellingen in via de normale bestellijstwerkwijze. Controleer klant, orderdatum, hoeveelheid, eenheid en minimale afname.|
|**4**|Controleer dat de bestelpartij voor verzending via webservice is ingesteld en dat de bestelling aan de verzendvoorwaarden voldoet.|
|**5**|Controleer vóór verzending de actieve lijst en periode. **Bestellingen ophalen binnen de opgegeven periode** bepaalt of die periode als orderselectie wordt gebruikt; ook andere filters kunnen de selectie beperken.|
|**6**|Kies **Internet → [leverancier] → Bestellingen versturen**. Kies zo nodig de externe lijst en bevestig de actie voor de juiste lokale lijst.|
|**7**|Lees de melding en controleer fouten per order. Bij twijfel controleert u de ontvangst bij de leverancier voordat u opnieuw verstuurt.|

Een selectie van zichtbare schermregels garandeert niet dat uitsluitend die bestellingen worden verzonden. De actieve lijst, leverancierskoppeling en orderfilters bepalen de verwerking.

|Resultaat|Vervolg|
|:--|:--|
|**Bestellingen succesvol verzonden**|Controleer bij ingebruikname en afwijkingen ook de ontvangst bij de leverancier.|
|**Niet alle orders verzonden**|Beoordeel de fouten per bestelling; een deel kan al verwerkt zijn.|
|**Er zijn geen bestellingen gevonden om te versturen**|Controleer lijst, sublijst, periode, verzendvoorwaarden en reeds verstuurde orders.|
|Time-out of verbindingsfout|Controleer eerst of orders toch zijn ontvangen en bepaal daarna wat nog moet worden verstuurd.|

**Zend Tijd is geen volledige ontvangstbevestiging.** Deze kan ook na verwerking met fouten per order zijn bijgewerkt.

Controleer bij wijzigingen **Verstuurde bestellingen overslaan**: met deze optie worden reeds als verstuurd gemarkeerde orders gefilterd. Ga er niet vanuit dat lokaal verwijderen automatisch extern annuleert. Stem een correctie die niet doorkomt af met de leverancier.

## Automatische verwerking

|Stap|Uitleg|
|:--|:--|
|**1**|Open **Relaties** bij de lokale bestellijst. Controleer leverancier, lijstcodes en subcodes en zet **Timer Active** aan voor de bedoelde relaties.|
|**2**|Controleer de weekdag: de automatische keuze gebruikt de externe lijstcode én de dag van de week.|
|**3**|Beoordeel **Timer alleen vandaag**. Bij automatisch ophalen wordt de periode op vandaag gezet; neem niet zonder controle aan dat iedere verzending hierdoor tot vandaag beperkt is.|
|**4**|Laat de beheerder de timerfunctie en uitvoermomenten kiezen uit de onderstaande tabel.|
|**5**|Controleer bij de afzonderlijke functies **Timer schema ID**. Voor verzending moet bij een schema anders dan Default het leveranciersschema daarmee overeenkomen.|
|**6**|Controleer **Timeout in seconde**; de standaard voor de communicatie is 80 seconden. Laat een aanpassing door de beheerder beoordelen.|
|**7**|Beoordeel **Bestellingen alleen versturen als deze op WebKlaar staan**. Indien actief wordt deze voorwaarde bij timerverzending toegepast.|
|**8**|Controleer **Email** voor signalering en wie meldingen opvolgt. Controleer na de eerste uitvoering de update, verzonden orders en ontvangst.|

|Timerfunctie|Doel|
|:--|:--|
|**Bestellijstkoppeling**|Eerst assortiment bijwerken, daarna bestellingen versturen.|
|**Bestellijstkoppeling bijwerken**|Alleen assortiment bijwerken.|
|**Bestellijstkoppeling versturen**|Bestellingen versturen.|

Automatische verwerking toont niet dezelfde interactieve meldingen als handmatige verwerking. Controleer dagelijks timer- en gebeurtenislogging; een ingesteld e-mailadres vervangt die controle niet.

## Eindklanten doorgeven

|Stap|Uitleg|
|:--|:--|
|**1**|Spreek met de leverancier gebundelde bestellingen of doorgifte per eindklant af. Zonder eindklantdoorgifte kunnen lokale orders worden gebundeld.|
|**2**|Zet bij de leverancier onder **Bestellijst koppeling** de optie **Bestellijst de echte klantcode meesturen** aan.|
|**3**|Zet **Klantcode in opmerking meesturen** uit als de code aan een debiteur moet worden gekoppeld.|
|**4**|Stel zo nodig bij de lokale debiteur **Deze debnr meesturen naar de externe leverancier** in met de bijbehorende keuze om dit nummer als debiteurnummer te versturen.|
|**5**|Laat de leverancier directe koppeling bij gelijke debiteurnummers of een vertaling via externe-debiteureninstellingen controleren. Verstuur een proef en controleer de ontvangende debiteur.|

## Aanvullende procesinstellingen

Laat de beheerder deze keuzes afstemmen op de werkafspraak en test één wijziging tegelijk.

|Instelling|Aandachtspunt|
|:--|:--|
|**Automatisch bestellijst dag bepalen**|Bij bepalen vanuit de verzendperiode moet één dag gekozen zijn.|
|**Orderdatum meesturen**|Controleer ontvangen datum en datumconversies aan beide kanten.|
|**Bestelling (eind)prijs sturen**|Stem af op **Meegestuurde prijs overnemen** bij de leverancier.|
|**S-vink baseren op aanwezigheid van prijs**|Een ontbrekende verkoopprijs kan tot onzichtbare regels leiden.|
|**S-vink ongemoeid laten bij het sturen van bestellingen**|Controleer of zichtbaarheid bij verzending behouden moet blijven.|
|**BestelKoppelingBehoudDeActiv**|Kan eerder gedeactiveerde bestelpartijen na ophalen gedeactiveerd houden.|
|**FlorisoftBestelKoppelMagZenden**|Indien actief wordt op **Mag Zenden** gefilterd.|
|**ActueleBestellingenVersturen**|Beperkt de verzending tot actuele bestellingen; overhevelen of Ctrl-B kan beïnvloeden wat nog wordt verstuurd.|
|**ClientDoetEerstCtrlB**|Voor Ctrl-B vóór de eerste verzending; kan het aanvankelijk verdeelde aantal buiten de verzending houden.|
|**Verstuurde bestellingen overslaan**|Filtert reeds als verstuurd gemarkeerde orders; controleer de gevolgen voor correcties.|

## Problemen oplossen

|Probleem|Controle en vervolgstap|
|:--|:--|
|Leverancier ontbreekt onder Internet|Controleer activering van de bestellijstkoppeling, type Florisoft, clientlicentie en relatie met de actieve lijst.|
|Inloggen mislukt|Controleer URL en inloggegevens. Laat de leverancier webservicetoegang, leveringsblokkade en beschikbaarheid controleren.|
|Geen externe lijsten|Laat toegang en openingstijden controleren. Controleer lokale lijst, weekdag en filters.|
|Artikelen ontbreken|Controleer S-vink en aanbod bij de leverancier, selectie met keuze en het negeren van regels zonder foto.|
|Verkoopprijs is leeg|Controleer de aangeleverde prijs, prijsbron en uw lokale verkoopprijsberekening.|
|Regels verdwijnen of worden gedeactiveerd|Controleer bronaanbod en instellingen voor verwijderen, S-vink en behoud van actieve status.|
|Handmatig werkt, timer niet|Controleer Timer Active, externe code, weekdag, timeruitvoering en het schema voor verzending.|
|Geen bestellingen gevonden|Controleer lijst, periode, verzending via webservice, Mag Zenden, WebKlaar bij de timer en overslaan van verstuurde orders. Ook vergrendelde orders worden niet verstuurd.|
|Sommige orders worden afgewezen|Controleer fouten per order en stem de ontvangstmogelijkheden af. Een afwijzing kan de lokale actieve status van de bestelpartij beïnvloeden.|
|Verkeerde klant of datum|Controleer eindklantdoorgifte, klantcodevertaling, Orderdatum meesturen en datumconversies.|
|Afwijkende aantallen na Ctrl-B|Controleer procesvolgorde en laat ActueleBestellingenVersturen en ClientDoetEerstCtrlB beoordelen.|
|Onzekere verzenduitkomst|Controleer eerst ontvangst, daarna verbinding en logging. Bepaal welke orders nog verwerkt moeten worden.|

Geef support lokale en externe lijstcode, leverancier, tijdstip, periode, betrokken bestelpartij en foutmelding. Deel geen wachtwoorden.

## Dagelijkse controlelijst

- [ ] De juiste lijst, sublijst en datum of periode staan geselecteerd.
- [ ] Het assortiment is bijgewerkt en prijzen, eenheden en minimale afnames zijn gecontroleerd.
- [ ] De bestellingen voldoen aan de verzendvoorwaarden.
- [ ] Verzendresultaten per order en onzekere ontvangsten zijn gecontroleerd.
- [ ] Timeruitvoering en meldingen zijn beoordeeld.
- [ ] Openstaande fouten hebben een eigenaar en vervolgstap.
