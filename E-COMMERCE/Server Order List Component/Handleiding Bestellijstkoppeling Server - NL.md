<img src="../../fslogo.png" alt="Florisoft-logo">

# Florisoft Handleiding Bestellijstkoppeling Server

Met de bestellijstkoppeling stelt u als leverancier assortiment beschikbaar aan een afnemer en ontvangt u diens bestellingen. Deze handleiding beschrijft de inrichting en het dagelijkse gebruik aan de **serverkant**. De koppeling gebruikt de **Florisoft-webservice tussen twee Florisoft-systemen**; voor Floriday en andere koppelingstypen gelden andere instellingen.

Voor de andere kant van de koppeling gebruikt u de [clienthandleiding](../Client%20Order%20List%20Component/Handleiding%20Bestellijstkoppeling%20Client%20-%20NL.md).

## Inhoudsopgave

[Voorbereiding](#voorbereiding)<br>
[Debiteur toegang geven](#debiteur-toegang-geven)<br>
[Bestellijst beschikbaar stellen](#bestellijst-beschikbaar-stellen)<br>
[Instellingen voor aanbod en bestellingen](#instellingen-voor-aanbod-en-bestellingen)<br>
[Eindklanten koppelen](#eindklanten-koppelen)<br>
[Proefbestelling controleren](#proefbestelling-controleren)<br>
[Dagelijks gebruik](#dagelijks-gebruik)<br>
[Problemen oplossen](#problemen-oplossen)<br>
[Dagelijkse controlelijst](#dagelijkse-controlelijst)

## Voorbereiding

U stelt als leverancier assortiment beschikbaar en ontvangt de bestellingen van de afnemer. Het ophalen en versturen wordt aan de clientkant gestart.

Laat de beheerder de bestellijstserverlicentie en een werkende Florisoft-webservice controleren. Spreek met de afnemer af welke lijsten, besteldagen, eenheden, prijzen en eindklantcodes worden gebruikt. Schermnamen kunnen per versie verschillen.

## Debiteur toegang geven

|Stap|Uitleg|
|:--|:--|
|**1**|Open **Constanten → Organen → Debiteurgegevens → Debiteuren** en open de debiteur van de afnemer. Maak deze zo nodig aan.|
|**2**|Open **Internet → Internet toegang**. Controleer **Deze klant heeft toegang via het Internet** en zet **Deze klant mag ophalen via de webservice koppelingen** aan.|
|**3**|Stel **Password voor klant** in. Spreek af welk **Userid** wordt gebruikt. Gewoonlijk is dit het debiteurnummer; een afzonderlijke inlognaam werkt alleen als de server daarvoor is ingericht.|
|**4**|Controleer dat de debiteur niet voor levering is geblokkeerd en sla de wijzigingen op.|
|**5**|Geef de afnemer de exacte webservice-URL, het Userid en het wachtwoord via het afgesproken kanaal. Laat de afnemer **Test Inloggen** uitvoeren.|

## Bestellijst beschikbaar stellen

|Stap|Uitleg|
|:--|:--|
|**1**|Open **Constanten → Locaties → Bestellijsten → Bestellijsten** en open de aan te bieden lijst. Vul bij een nieuwe lijst een herkenbare **Lijstcode** en **Omschrijving** in.|
|**2**|Controleer de dag van de week en het assortiment. Stem de dag af met de lokale lijst bij de afnemer.|
|**3**|Open **Internet Toegang** en controleer **Deze bestellijst staat open op de webshop** en de openingstijden.|
|**4**|Open **Toegankelijke Debiteuren** en geef de debiteur van de afnemer toegang.|
|**5**|Controleer op de bestelpartijen de S-vink, omschrijving, kenmerken, prijzen, verkoopeenheid, inhoud kolli en minimale afname. Sla de wijzigingen op.|

De S-vink bepaalt de webshopzichtbaarheid. Het uiteindelijke aanbod via de koppeling hangt ook af van de instellingen bij de debiteur.

## Instellingen voor aanbod en bestellingen

Open bij de debiteur **Internet → Webservice Bestellijst**. Stel alleen de opties in die bij de afgesproken werkwijze horen.

|Instelling|Toepassing|
|:--|:--|
|**Alle bestelpartijen sturen, ongeacht de S vink**|Gebruik dit als ook regels zonder S-vink moeten worden aangeboden.|
|**Artikelgroepen en productgroepen sturen**|Gebruik dit als de afnemer de groepsinformatie nodig heeft.|
|**Bestelpartijen ophalen via Webshopcache**|Laat deze keuze aansluiten op de serverinrichting.|
|**Bestellingen interne Verkoopeenheid versturen**|Stem interne of externe verkoopeenheden af en controleer het resultaat met een proefregel.|
|**Kale prijs meesturen van bestelpartijen**|Stem af welke prijsinformatie de afnemer nodig heeft en controleer diens prijsberekening.|
|**Meegestuurde prijs overnemen**|Gebruik dit als de ontvangen bestelling de prijs moet bepalen. Controleer de combinatie met de prijs die de client meestuurt.|
|**Mag bestellingen plaatsen op inactieve bestelpartijen**|Laat de beheerder beoordelen of dit past bij uw proces; activeer dit niet uitsluitend om een afwijzing te omzeilen.|

Maak afzonderlijke afspraken over orderdatum en eventuele datumconversies. Een lokaal ingevoerde orderdatum hoeft na conversie niet dezelfde datum aan de serverkant op te leveren.

## Eindklanten koppelen

Spreek af of de afnemer gebundeld bestelt of de eindklant per bestelling doorgeeft.

|Werkwijze|Inrichting|
|:--|:--|
|Dezelfde debiteurnummers|Gebruik **Ontvangen eindklant direct koppelen aan interne debiteur** als de ontvangen code rechtstreeks uw interne debiteurnummer is.|
|Verschillende debiteurnummers|Zet de directe koppeling uit en leg de vertaling vast via **Debiteur externe debiteur instellingen**.|

Laat de afnemer **Bestellijst de echte klantcode meesturen** aanzetten en **Klantcode in opmerking meesturen** uitzetten wanneer de code aan een debiteur moet worden gekoppeld. Laat zo nodig per eindklant een afwijkende externe klantcode instellen. Controleer de koppeling met één bekende eindklant voordat u uitbreidt.

## Proefbestelling controleren

Spreek af dat een proefbestelling wordt geplaatst: deze wordt in uw systeem aangemaakt of bijgewerkt.

|Stap|Uitleg|
|:--|:--|
|**1**|Laat de afnemer het assortiment handmatig ophalen en controleer samen de gekozen externe lijst.|
|**2**|Laat één kleine bestelling plaatsen en versturen via **Internet → [leverancier] → Bestellingen versturen** aan de clientkant.|
|**3**|Controleer de ontvangen bestelling: bestellijst, debiteur, eventuele eindklant, orderdatum, aantal, eenheid en prijs.|
|**4**|Controleer bijvoorbeeld bij 2 kolli met 20 stuks per kolli dat 2 kolli / 40 stuks wordt verwerkt met de afgesproken prijsbasis.|
|**5**|Test samen de wijzigings- en eventuele annuleringsprocedure. Ga er niet vanuit dat lokaal verwijderen bij de afnemer automatisch annuleert.|
|**6**|Laat de afnemer automatische verwerking pas activeren als ophalen, versturen en ontvangst correct zijn gecontroleerd.|

## Dagelijks gebruik

|Stap|Uitleg|
|:--|:--|
|**1**|Controleer vóór het bestelmoment of de juiste lijsten en bestelpartijen beschikbaar zijn. Houd prijzen, eenheden, minimale afname en openingstijden bij.|
|**2**|Controleer de ontvangen bestellingen op klant, datum, hoeveelheid en prijs. Laat de afnemer bij afwijkingen diens verzendresultaat per order beoordelen.|
|**3**|Stem wijzigingen, vervallen aanbod en uitzonderingen tijdig af. Het bijwerken bij de client kan regels wijzigen, deactiveren of, afhankelijk van de instellingen, verwijderen.|
|**4**|Controleer bij een onzekere verzenduitkomst eerst of de bestelling al is ontvangen, voordat de afnemer opnieuw verstuurt.|
|**5**|Controleer aan het einde van de dag of de verwachte bestellingen zijn ontvangen en wijs openstaande fouten toe aan een verantwoordelijke.|

**Let op:** een bijgewerkte **Zend Tijd** bij de client is geen bewijs dat alle bestellingen zijn geaccepteerd. Ook na een verwerking met fouten per order kan deze tijd zijn bijgewerkt. De clienttimer voert het ophalen en/of versturen uit; daarvoor hoeft u als servergebruiker geen clienttimer in te richten.

## Problemen oplossen

|Probleem|Controle en vervolgstap|
|:--|:--|
|Afnemer kan niet inloggen|Controleer URL, Userid, wachtwoord, webservicetoegang, leveringsblokkade en de beschikbaarheid van de webservice.|
|Afnemer ziet geen bestellijst|Controleer toegankelijke lijsten, openingstijden en de afgesproken weekdag. Laat de afnemer ook diens weekdagfilter controleren.|
|Artikelen ontbreken|Controleer de S-vink en **Alle bestelpartijen sturen, ongeacht de S vink**. Laat de afnemer selectie- en fotofilters controleren.|
|Bestelling komt op verkeerde debiteur|Controleer ontvangen eindklantcode en directe koppeling of externe-debiteurenvertaling.|
|Aantal, prijs of datum wijkt af|Vergelijk eenheden, prijsafspraak en datumconversies aan beide kanten. Controleer of de client al via Ctrl-B heeft verdeeld.|
|Een deel wordt afgewezen|Vergelijk de foutmelding per order met de bestelpartij en de ontvangstmogelijkheden. Een deel kan al wel ontvangen zijn.|
|Time-out bij afnemer|Controleer eerst de ontvangen orders en daarna de verbinding. Bepaal samen wat nog moet worden verstuurd.|

Geef bij een storing de lijstcode, het tijdstip, de betrokken bestelpartij, de gekozen datum en de foutmelding door aan support. Deel geen wachtwoorden.

## Dagelijkse controlelijst

- [ ] Assortiment, prijzen en eenheden zijn actueel.
- [ ] De afnemer heeft toegang tot de bedoelde lijst.
- [ ] De verwachte bestellingen zijn ontvangen en gecontroleerd.
- [ ] Wijzigingen en onzekere uitkomsten zijn afgestemd.
- [ ] Openstaande fouten hebben een eigenaar en een vervolgstap.
