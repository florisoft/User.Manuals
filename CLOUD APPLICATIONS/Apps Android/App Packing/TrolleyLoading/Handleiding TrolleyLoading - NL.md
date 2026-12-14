![Florisoft logo](https://raw.githubusercontent.com/florisoft/User.Manuals/main/fslogo.png)

# Handleiding – TrolleyLoading

## Wat is TrolleyLoading?

TrolleyLoading ondersteunt het volledige karopbouwproces: een order selecteren, een kar aanmaken of openen, producten en dozen registreren en de kar gereedmelden voor transport.

De app helpt magazijnmedewerkers om steeds met de juiste order en kar te werken. De voortgang is direct zichtbaar en iedere scan wordt gecontroleerd voordat een product of verpakking op de kar wordt geregistreerd.

Welke orders, productgegevens, filters, barcodes en karacties beschikbaar zijn, hangt af van de ingestelde policies.

## Voorwaarden

Voor het gebruik van TrolleyLoading zijn minimaal nodig:

- toegang tot de usecase `Logistics.Packing.TrolleyLoading`;
- een geldige Florisoft-gebruiker en verkoperscode;
- minimaal één toegestane karfustcode in `ValidTrolleyPackagingCodes`;
- de juiste barcodedecoders voor de gebruikte order-, product-, doos- en karstickers;
- een scanner wanneer de scanflows worden gebruikt.

Voor het automatisch afdrukken van karlabels en karklaarlijsten moeten ook een printer en afdruklay-out zijn ingesteld. Voor een FSQR-karlabel kiest u een FSQR-configuratie met het kar-ID en gebruikt u de variabele `FSQR` in de labelopmaak. Dit geldt ook voor karlabels vanuit de transportplanning. Adreslabels en uitzonderingsregistratie vereisen daarnaast de bijbehorende add-on en licentie.

## Werkwijze

### Stap 1: een order zoeken of scannen

Na het invoeren van de verkoperscode opent het orderoverzicht. U ziet de klant of hub en de voortgang van de karren en colli. Afhankelijk van de ingestelde groepering werkt u per ordernummer of met meerdere orders als één klant- of hubgroep. Als `EnableVolumeIndication` actief is, toont het overzicht ook het opgebouwde, totale en resterende volume.

U kunt een order op verschillende manieren openen:

1. selecteer de order in de lijst;
2. zoek op klant- of hubcode, naam of sleutel;
3. kies een datum in de kalender;
4. scan een ondersteunde order- of productbarcode;
5. scan de barcode van een bestaande kar.

Een scan van een bestaande kar opent automatisch de bijbehorende order en activeert de kar. Wanneer geen order of kar wordt gevonden, toont de app een melding en blijft de huidige context ongewijzigd.

Trek de lijst omlaag om orders en voortgang te verversen. Actieve filters en de ingestelde sortering blijven daarbij behouden.

De lijst wordt vooraf beperkt door de policies. Daardoor kunnen bijvoorbeeld alleen karopbouwklanten, bepaalde datums, afdelingen, voorraden of standaard karlocaties zichtbaar zijn. Orders zonder zichtbare op te bouwen regels worden niet getoond.

### Stap 2: de order controleren en het werk plannen

Als inpakinstructies zijn ingeschakeld, verschijnt bij het handmatig selecteren van een klant of order één melding met de instructies voor de geselecteerde orders. Lees de instructies en sluit de melding om verder op te bouwen. Er wordt geen leesbevestiging vastgelegd. Bij klantgroepering staan verschillende instructies onder elkaar; dezelfde tekst wordt eenmaal getoond. Bij lege instructies of een hub verschijnt geen melding.

Het orderdetail toont de actieve klant of hub en de voortgang. Bij verwerking per ordernummer ziet u het betreffende ordernummer; bij klant- of hubgroepering werkt u met de onderliggende orders samen. U ziet hoeveel karren compleet zijn en hoeveel colli al zijn opgebouwd.

Via het menu zijn, afhankelijk van de configuratie, de volgende read-only overzichten beschikbaar:

- **Vooruitkijken / Look ahead:** toont alleen de nog op te bouwen colli, gegroepeerd op fustcode en steellengte. Bij een hub worden de gegevens per klant gegroepeerd.
- **Toon order:** toont de volledige order, inclusief de opgebouwde en nog op te bouwen regels en de voortgang per product.

Gebruik deze overzichten om de verdeling over de beschikbare karren te plannen. Teruggaan sluit de order niet en behoudt de actieve context.

### Stap 3: een kar openen of toevoegen

Bestaande karren staan in het orderdetail. De status en voortgang zijn per kar zichtbaar. Afgeronde karren krijgen de status **Compleet**.

Een bestaande kar opent u door deze te selecteren of door de karbarcode te scannen. Dit kan ook met een FSQR-code die het kar-ID bevat, mits de FSQR-decoder voor het betreffende scherm is ingeschakeld.

Een nieuwe kar maakt u als volgt aan:

1. kies **Nieuwe kar toevoegen**;
2. selecteer de fustcode van de kar;
3. scan of voer een karbarcode in wanneer dit verplicht is;
4. bevestig de invoer.

Als maar één karfustcode is toegestaan, wordt deze automatisch gebruikt. Handmatig ingevoerde barcodes worden als hoofdletters opgeslagen. De app controleert onder andere de maximale lengte en of de barcode al binnen de order wordt gebruikt.

#### Karbarcode per fustcode bepalen

U bepaalt per karfustcode of de medewerker een bestaande karbarcode moet koppelen of dat Florisoft zelf een barcode voor de nieuwe kar aanmaakt. Open in de Backoffice de betreffende **fustcode** en zet de instelling **Verplicht karbarcode via karopbouw** aan of uit:

| Instelling | Gevolg bij het aanmaken van een kar met deze fustcode |
| --- | --- |
| Aan | De dialoog voor de karbarcode verschijnt. De medewerker scant of voert de barcode van de fysieke kar in; deze barcode wordt aan de nieuwe kar gekoppeld. |
| Uit | Er verschijnt voor deze fustcode geen barcode-invoer en Florisoft maakt de karbarcode zelf aan. |

`TrolleyHandling → NewTrolley → RequireCustomTrolleyBarcode` is een algemene overrule: als deze policy aan staat, vraagt TrolleyLoading bij **alle** karfustcodes om een barcode, ook wanneer **Verplicht karbarcode via karopbouw** bij een fustcode uit staat. Laat deze policy dus uit wanneer het gedrag werkelijk per fustcode moet verschillen.

Na het aanmaken opent de nieuwe kar direct of blijft u in het karoverzicht. Dit wordt bepaald door `CreateNewTrolleyAndOpenDetails`. Als de labelprinter actief is, wordt automatisch een karlabel afgedrukt. Een mislukte print blokkeert de aangemaakte kar niet; het label kan later via het actiemenu opnieuw worden afgedrukt.

Bij hubs kan de kar, afhankelijk van `RegisterTrolleyOnInvoice`, ook op de daarvoor bestemde fustfactuur worden geregistreerd. Wanneer slotplatenregistratie als aanvullende aanmaakactie is ingesteld, wordt de nieuwe kar tevens in de slotplatenregistratie opgenomen.

### Stap 4: producten en dozen op de kar plaatsen

Open een kar. Het kardetail bevat twee hoofdonderdelen:

- **Opgebouwd:** producten en verpakkingen die al op de actieve kar staan;
- **Op te bouwen:** producten die nog voor de actieve order moeten worden verwerkt.

Bij klant- of hubgroepering bevat **Op te bouwen** de producten uit de onderliggende orders van die groep, binnen de ingestelde filters. U kunt producten uit verschillende ordernummers op dezelfde actieve kar registreren. De voortgang wordt voor de groep bijgewerkt. Ook scans, productdetails en correcties gebruiken de actieve groep en kar.

U kunt de op-te-bouwen lijst filteren met de beschikbare filters en, als `ShowSearchBox` actief is, zoeken op productomschrijving.

#### Handmatig registreren

1. selecteer een product in **Op te bouwen**;
2. controleer de productgegevens;
3. kies **Zet op kar**;
4. voer zo nodig het aantal colli, stelen of bossen in;
5. bevestig de registratie.

De ingestelde `ToProcessQuantityMode` bepaalt welke hoeveelheid wordt gevraagd. Wanneer precies één colli resteert, kan de app deze direct verwerken zonder een overbodige aantalsvraag.

Als `ShowAdvancedProductDetails` actief is, kunt u voor het plaatsen ook het aantal en de fustcode aanpassen. Een aangepast aantal kan de oorspronkelijke orderregel splitsen. Alleen fustcodes uit `AllowedPackagingCodesForTrolleyItems` zijn dan beschikbaar.

#### Registreren met een scan

Scan in het kardetail een ondersteunde product- of doosbarcode. De app zoekt het bijbehorende orderitem en voert de ingestelde controles uit. Bij een geldige scan wordt het item op de actieve kar gezet en wordt de voortgang direct bijgewerkt.

Afhankelijk van `ShowProductDetailsOnScan` opent eerst het productdetail of wordt de registratie direct uitgevoerd. Een volledig opgebouwd of al verwerkt item wordt niet nogmaals toegevoegd; de melding vermeldt dat het item al is gescand of volledig is opgebouwd.

Wanneer een gescande verpakking meerdere producten bevat, worden de bijbehorende inhoudsregels samen op de kar geregistreerd.

#### Productdetails bekijken

Selecteer een product of verpakking in **Opgebouwd** of **Op te bouwen** om details te bekijken. Welke gegevens zichtbaar zijn en in welke volgorde, wordt bepaald door `AvailableProductDetails`.

Bij een product staat bovenaan de statusbalk. Open **Status log** om de logistieke statustijdlijn van het orderitem te bekijken. Opeenvolgende registraties met dezelfde status worden gegroepeerd; alleen de meest recente registratie uit zo'n reeks wordt getoond. De algemene policy `Apps_Logistics_ShowLogisticStatusOptions` bepaalt welke processen zichtbaar zijn. Als deze lijst leeg is, wordt de statuslog niet getoond.

Bij een verpakking ziet u de inhoud. Bij een product kunnen onder andere aantal, lengte, klant, leverancier, picktijd, picker, fustcode, fustaantal, fustomschrijving en voorraadgegevens worden getoond. Wanneer het product al gedeeltelijk is opgebouwd, ziet u ook op welke karren de aantallen zijn geregistreerd.

Bij planten en tuinplanten gebruikt TrolleyLoading **S2** als lengte. **S1** is bij planten de potmaat en wordt daarom niet als plantlengte getoond. Bij overige productsoorten blijft de lengte uit **ARTLEN** afkomstig. Dit geldt voor **Op te bouwen**, **Opgebouwd**, **Vooruitkijken**, **Toon order** en de productdetails.

Als **Fustcode** en **Fustaantal** via `AvailableProductDetails` worden getoond, kunt u deze waarden wijzigen. Voor **Fustcode** opent een lookup met de waarden uit `AllowedPackagingCodesForTrolleyItems`; de bestaande fustcode blijft direct zichtbaar. Na bevestiging worden de gewijzigde waarden op de orderregel opgeslagen. Bij een reeds geprinte factuur wordt de wijziging geblokkeerd en meldt de app dat de orderitems niet meer gewijzigd mogen worden.

### Stap 5: de opbouw controleren en corrigeren

Controleer in **Opgebouwd** of alle producten en dozen op de juiste kar staan. Een afzonderlijk product of een verpakking kan na bevestiging van de kar worden verwijderd. De ordervoortgang wordt daarna hersteld zodat het item opnieuw kan worden opgebouwd.

Als u in **Opgebouwd** een product van een interne drager selecteert om te verwijderen, vraagt de app of u alle items van die drager wilt verwijderen. Controleer het dragernummer en kies een optie.

- **Ja** haalt alle items van deze drager van de kar. De producten blijven aan de drager gekoppeld.
- **Nee** haalt alleen het geselecteerde product van de kar én uit de interne drager. De overige producten blijven op de drager en op de kar.
- **Annuleren** laat de kar en de interne drager ongewijzigd.

Voor meerdere correcties kunt u via **Acties → Correctiemodus starten** werken:

1. start de correctiemodus;
2. scan het product of de verpakking die van de actieve kar moet worden verwijderd;
3. controleer de bevestigingsmelding;
4. scan zo nodig het volgende item;
5. sluit de correctiemodus via de actieve melding.

De app verwijdert alleen items die bij de actieve order en kar horen. Bij een ongeldige scan blijft het item staan en wordt de reden getoond.

Als de add-on `ExceptionRegistration` actief is, kunt u vanuit zowel **Opgebouwd** als **Op te bouwen** een afwijking registreren, bijvoorbeeld voor een beschadigd of niet leverbaar product. De regel verdwijnt daarna uit de normale opbouwlijst en de uitzondering wordt als TrolleyLoading-registratie vastgelegd.

### Stap 6: de kar afronden

Kies **Compleet melden** wanneer de kar gereed is.

Afhankelijk van de configuratie kunt u vóór het afronden nog extra elementen registreren, zoals platen, opzetrekken of ander fust. Controleer de aantallen en bevestig daarna dat de kar compleet is.

Na een succesvolle afronding:

- krijgt de kar de status **Compleet**;
- keert u terug naar het orderdetail;
- wordt de bijgewerkte kar- en ordervoortgang getoond;
- wordt, wanneer de afrondprinter actief is, automatisch de karklaarlijst of het karlabel afgedrukt.

Een complete kar blijft zichtbaar volgens de ingestelde bewaartermijn in `CompletedTrolleyVisibleFromDays`.

### In de Backoffice zien welke regels op welke kar staan

Open in het factuurdetailscherm de opgebouwde regels en maak zo nodig via de kolomkiezer de volgende kolommen zichtbaar:

| Kolom | Betekenis |
| --- | --- |
| **Karnr** | Het karnummer of de karnummers waarop de factuurregel is opgebouwd. Gebruik deze kolom om de regel aan een kar te koppelen. |
| **Aantal op kar** | Het aantal van de factuurregel dat al op een kar is gezet. |

Filter of groepeer op **Karnr** om alle factuurregels van dezelfde kar samen te zien. De kolommen zijn beschikbaar bij de status **Opgebouwd**; bij nog op te bouwen regels zijn ze niet van toepassing.

## Karacties

Het menu **Acties** kan de volgende functies bevatten. `AvailableTrolleyActions` bepaalt welke acties zichtbaar zijn en in welke volgorde.

| Actie | Werking |
| --- | --- |
| **Zet kar over** | Vervangt de externe barcode van de actieve kar door een nieuw gescande of ingevoerde barcode. |
| **Extra elementen beheren** | Registreert aantallen platen, rekken of ander toegestaan fust bij de order en kar. |
| **Kar wijzigen** | Wijzigt de karfustcode. Als de nieuwe fustcode een barcode vereist, moet deze direct worden gescand of ingevoerd. |
| **Karsticker herprinten** | Drukt het label van de bestaande kar opnieuw af. |
| **Adreslabel afdrukken** | Start de adreslabelworkflow voor de actieve klant of hub, als licentie en add-on actief zijn. |
| **CMR afdrukken** | Plant een CMR-afdruk voor de actieve klant- of huborder in. |
| **Kar verwijderen** | Haalt alle producten en dozen van de kar en verwijdert de kar uit de order. |
| **Kar leegmaken** | Haalt alle producten en dozen van de kar, maar behoudt de kar zelf. |
| **Correctiemodus starten** | Verwijdert reeds opgebouwde producten of verpakkingen één voor één door ze te scannen. |

Voor leegmaken en verwijderen vraagt de app altijd om bevestiging. De voortgang van de betreffende orderregels wordt hersteld.

### CMR afdrukken

Voeg `PrintCMR` toe aan `AvailableTrolleyActions` om de actie **CMR afdrukken** beschikbaar te maken. Kies deze actie bij de actieve klant- of huborder om de CMR-opdracht in de bestaande wachtrij te plaatsen. De melding bevestigt dat de opdracht is ingepland; de Backoffice-printer, CMR-lay-out en het bijbehorende timerproces verwerken de daadwerkelijke afdruk daarna.

Bij een hub bepaalt `Apps_Logistics_Labeling_CMRPrintHubQueueMode` hoe de wachtrij wordt gevuld: `PerCustomerOrder` maakt een regel per klantorder en `HubOrder` maakt één regel voor de nog niet geprinte klantorders van dezelfde hub met hetzelfde ordernummer. Controleer na het inplannen altijd de daadwerkelijke CMR-afdruk. Is een order al ingepland of geprint, dan toont de app de bestaande terugmelding; bij een hub kan een deel van de orders al verwerkt zijn.

Zie [CMR-printer en wachtrij instellen](../../Additional%20actions/CMR/Handleiding%20CMR%20afdrukken%20-%20NL.md) voor de inrichting in de Backoffice, een testafdruk en hulp als de CMR uitblijft.

## Omgekeerd karren opbouwen

Als `AllowReverseLoading` actief is, begint de medewerker met het product in plaats van met de kar:

1. scan een productbarcode op de omgekeerd-opbouwen scanpagina;
2. de app zoekt de bijbehorende order en actieve karren;
3. bij één actieve kar opent de app die kar; bij geen of meerdere actieve karren opent het orderdetail;
4. controleer de banner met het wachtende product en het nog op te bouwen aantal;
5. scan de barcode van de juiste kar om de koppeling te bevestigen.

Wilt u direct een bestaande kar openen? Scan de karbarcode op de scanpagina. De bijbehorende kar en de kar-/orderdetailweergave worden geopend.

Alleen het openen of selecteren van een kar registreert het product nog niet. De karbevestigingsscan is verplicht. Na een geldige scan wordt het product gekoppeld en keert de app terug naar de scanpagina voor het volgende product.

Wilt u nog producten toevoegen aan een kar met status **Compleet**? Als `AllowReverseLoadingOnCompletedTrolleys` actief is, kunt u ook de barcode van een complete kar scannen om het wachtende product op die kar te plaatsen. Als deze instelling uit staat, kunt u bij omgekeerd opbouwen alleen op actieve karren plaatsen. De overige controles blijven gelden.

U kunt het wachtende product via de banner annuleren. Een nieuwe productscan vervangt altijd de bestaande wachtende scan.

## Externe leveranciersbarcodes

TrolleyLoading kan KOWADI-product- en doosbarcodes van leveranciers verwerken. Hiervoor moeten `ExternalBarcodePrefixes`, de juiste decoder en, voor externe dozen, `DefaultExternalPackagingCode` zijn ingesteld.

Externe barcodes kunnen alleen binnen een actieve kar worden gescand en kunnen geen order openen.

- Een geldige productbarcode koppelt het nog te verwerken aantal van het gevonden orderitem aan de actieve kar.
- Een geldige doosbarcode maakt een doos aan en koppelt alle geldige inhoudsregels in één handeling aan de actieve kar.
- Als een hub meerdere mogelijke klanten bevat, vraagt de app voor welke klant wordt opgebouwd.

De normale controles en aanvullende acties voor het op de kar zetten blijven van toepassing.

## Policies instellen

Open in de Backoffice het constantenscherm en ga naar **Systeem → Users → Policy Beheer**. De instellingen staan onder `Apps → Logistics → Packing → TrolleyLoading`.

### Algemene instellingen

De inrichting begint met `ValidTrolleyPackagingCodes`. Hier legt u vast welke fustcodes als kar of ladingdrager mogen worden gebruikt. Zonder minimaal één geldige code kan een medewerker geen nieuwe kar aanmaken. Met `ExcludedOrderNumbers` sluit u specifieke ordernummers uit van zowel het orderoverzicht als de verwerking via een productscan. `ExcludedCustomerCodes` doet hetzelfde voor alle orders van de gekozen klanten.

Wanneer verschillende klanten via een hub worden verwerkt, bepaalt `EnableHubGrouping` of de orders per hub worden samengevoegd. Daarna kunt u de inhoud van de order verder beperken. `FilterStockCodes` zorgt ervoor dat alleen regels uit de ingestelde voorraden zichtbaar zijn en `FilterDepartmentCodes` doet dit op basis van afdeling. Deze filters verbergen de regels in de overzichten. Wilt u ook voorkomen dat een verborgen regel alsnog wordt gescand, neem dan de bijbehorende controles op in `EnabledOrderLineValidationOptions`. Nieuwe karren en externe dozen krijgen de afdeling uit `DefaultDepartmentId` wanneer die instelling is ingevuld.

### OrderOverview

Wilt u de medewerker vóór het opbouwen wijzen op bijzondere inpakafspraken? Zet dan `Apps → Logistics → Packing → TrolleyLoading → OrderOverview → ShowPackingInstructions` aan. Gebruik **Debiteur → Factuur → Factuurtekst → Inpak instructies** als klantstandaard. Deze tekst wordt overgenomen op de orderkop en kan daar voor een afwijkende order worden aangepast. TrolleyLoading toont de instructie uit de orderkop; de instructie bij **Stickers → Verdeelstickers** wordt hiervoor niet gebruikt. Sla wijzigingen op en laad de app opnieuw voordat u de instructies controleert.

Bij het openen van TrolleyLoading stelt Florisoft eerst het orderoverzicht samen. `DateFilterType` bepaalt of daarvoor bijvoorbeeld de orderdatum, besteldatum, vertrekdatum of leverdatum wordt gebruikt. Met `FilterDateFromDays` en `FilterDateToDays` stelt u de standaardperiode rond vandaag in. Orders waarbij het gekozen datumveld leeg is, worden alleen meegenomen als `AllowOrdersWithEmptyDates` actief is. Wanneer een medewerker zelf een datum in de kalender kiest, zorgt `EnableFilterOnSelectedDate` ervoor dat uitsluitend orders van die ene datum worden getoond.

Niet iedere order binnen die periode hoeft geschikt te zijn voor karopbouw. In `FilterOptions` kiest u daarom de controles waarmee Florisoft bepaalt welke orders worden ingeladen. Met `SortingOption` bepaalt u de volgorde van de orders.

#### Orders per bandafgang tonen

Vul bij `OrderOverview` → `FilterByDefaultTrolleyLocations` per situatie één of meer toegestane karopbouwlocaties in. Laat de lijst leeg om alle locaties toe te staan. De app controleert per order eerst de karlocatie op de orderkop (`ORDERKOPA.KARLOCATIE`). Alleen als die leeg is, geldt de standaard karopbouwlocatie van de debiteur (`DEBITEUR.DEFKARLOC`).

Voorbeeld: de debiteur staat standaard op `BAND1`. Gaat één order vandaag via `BAND2`? Vul dan `BAND2` in op die order en trek de orderlijst omlaag om te verversen. In een situatie met alleen `BAND1` verdwijnt die order en kunt u de producten van die order ook via een scan niet opbouwen. De debiteur blijft zichtbaar zolang er andere passende orders zijn.

Met `OrdersGroupedBy` bepaalt u welke orders van dezelfde klant of hub samen worden verwerkt. U kunt apart blijven werken per ordernummer, groeperen op een datum of alle geselecteerde orders van de klant of hub samen verwerken. Dit geldt voor het orderoverzicht én voor de verdere verwerking van producten op de kar. De ingestelde order- en productfilters blijven van toepassing.

#### Groeperingsoptie kiezen

De opties staan onder `Apps → Logistics → Packing → TrolleyLoading → OrderOverview → OrdersGroupedBy`:

| Optie | Welke orders worden samen verwerkt? |
| --- | --- |
| **Ordernummer** | Orders van dezelfde klant of hub met hetzelfde ordernummer. Dit is de bestaande werkwijze. |
| **Subklant binnen hoofdklant** | Orderregels per hoofdklant en ordernummer, gegroepeerd per subklant of gezamenlijke subklanthub. |
| **Volledig op klant en/of hub** | Alle geselecteerde orders van dezelfde klant of hub, ongeacht ordernummer of datum. |
| **Groepeer op orderdatum** | Orders van dezelfde klant of hub met dezelfde orderdatum. |
| **Groepeer op vertrekdatum** | Orders van dezelfde klant of hub met dezelfde vertrekdatum. |
| **Groepeer op leverdatum** | Orders van dezelfde klant of hub met dezelfde leverdatum. |
| **Groepeer op besteldatum** | Orders van dezelfde klant of hub met dezelfde besteldatum. |

Voor de overige opties bepaalt `EnableHubGrouping` of de groepering op de klant of de hub is gebaseerd. Staat deze policy uit, dan blijven verschillende klanten gescheiden. Staat deze aan, dan worden orders van klanten binnen dezelfde ingerichte hub volgens de gekozen optie gegroepeerd.

Bij **Subklant binnen hoofdklant** kunnen subklanten met dezelfde geldige hub, hoofdklant en hetzelfde ordernummer samen op een kar worden opgebouwd. Zonder geldige hub krijgt iedere subklant een eigen groep. De oorspronkelijke order blijft op de hoofdklant staan. De hoofdklant staat op de orderkaart en bij een subklanthub tonen de productregels de subklant.

Kies **Subklant binnen hoofdklant** bij `OrdersGroupedBy` en voeg onder `ProductHandling → EnabledOrderLineValidationOptions` de controle **Klant is geldig (SUB / SUB-HUB)** toe. Deze controle voorkomt dat producten buiten de actieve groep op de kar worden geplaatst. Sla de instellingen op en laad de app opnieuw. Controleer ook de ingestelde filters wanneer producten ontbreken.

Bij een datumoptie hoeven de ordernummers niet gelijk te zijn. De groeperingsdatum wordt in het overzicht getoond. Bijvoorbeeld: kies **Groepeer op vertrekdatum** wanneer u alle orders voor een klant die op dezelfde dag vertrekken samen wilt opbouwen. Twee orders met vertrekdatum 5 oktober komen in één groep; een order met vertrekdatum 6 oktober komt in een andere groep. Selecteer de gewenste groep om alleen de bijbehorende producten op de actieve kar te verwerken.

`DateFilterType` en `OrdersGroupedBy` hebben ieder een eigen functie. Het datumfilter bepaalt **welke orders worden geselecteerd**; de groepering bepaalt **welke van die orders samen worden verwerkt**. U kunt bijvoorbeeld op leverdatum filteren en de geselecteerde orders vervolgens per vertrekdatum groeperen. Controleer daarom beide instellingen wanneer een verwachte order niet in een groep staat.

#### Meerdere ordernummers op één kar verwerken

Gebruik deze inrichting wanneer een klant meerdere kleine orders heeft en u deze samen op een kar wilt opbouwen. Bijvoorbeeld: één debiteur heeft twee orders met elk drie colli. De medewerker opent dan één klantgroep en kan de zes colli op dezelfde kar verwerken.

1. Open **Systeem → Users → Policy Beheer** in het constantenscherm van de Backoffice en selecteer de policy die voor de medewerker geldt.
2. Ga naar `Apps → Logistics → Packing → TrolleyLoading → OrderOverview` en kies bij `OrdersGroupedBy` **Volledig op klant en/of hub**. Wilt u de orders per dag gescheiden houden, kies dan de passende datumoptie uit de tabel hierboven.
3. Bepaal onder `TrolleyLoading` met `EnableHubGrouping` of u per klant of per hub werkt:

| `EnableHubGrouping` | Gevolg bij **Volledig op klant en/of hub** |
| --- | --- |
| Uit | Orders met verschillende ordernummers van dezelfde debiteur worden samen verwerkt. |
| Aan | Orders van klanten die bij dezelfde hub horen worden samen verwerkt. Zorg dat de juiste hub bij deze klanten is ingericht. |

4. Sla de policy op en laad de instellingen opnieuw in TrolleyLoading, bijvoorbeeld door de app opnieuw te starten.
5. Open de gewenste klant- of hubgroep in het orderoverzicht. Controleer bij datumgroepering ook de getoonde datum en maak een **nieuwe kar** aan binnen deze groep.
6. Open de nieuwe kar of scan de bijbehorende karbarcode en registreer de producten uit de verschillende orders.

Gebruik na het omschakelen een nieuwe kar met de bijbehorende barcode. Een bestaande kar kan onder de eerdere groepering zijn aangemaakt en daardoor niet binnen de nieuwe groep worden gevonden. Bij het wisselen van deze instellingen ziet u alleen de karren binnen de gekozen groep; karren uit een andere groep zijn niet verdwenen en worden weer zichtbaar zodra u terugschakelt.

Voor de bestaande werkwijze per ordernummer kiest u **Ordernummer**. `EnableHubGrouping` bepaalt ook daarbij of de klant of de hub als uitgangspunt wordt gebruikt.

Ook het gedrag van zoeken en scannen wordt in dit onderdeel ingesteld. Met `FilterOrdersByScanAction` wordt een gescande waarde als zoekopdracht gebruikt. `ValidBarcodeDecodeOptions` bepaalt welke order-, product- of karbarcodes vanuit het orderoverzicht worden herkend. Als medewerkers naast colli en karren ook de volumeverdeling moeten zien, schakelt u `EnableVolumeIndication` in. Afgeronde karren blijven ten slotte nog het aantal dagen zichtbaar dat in `CompletedTrolleyVisibleFromDays` is vastgelegd.

### TrolleyHandling en NewTrolley

Zodra een order is geopend, bepaalt `TrolleySortingStrategy` hoe de bijbehorende karren worden gerangschikt. De `ValidBarcodeDecodeOptions` onder `TrolleyHandling` geven aan welke barcodes een kar mogen openen of activeren. In het kardetail bouwt Florisoft het actiemenu op basis van `AvailableTrolleyActions`; niet alleen de beschikbare acties, maar ook hun volgorde komt uit deze instelling.

Bij het aanmaken van een kar wordt eerst gecontroleerd of een eigen barcode nodig is. `RequireCustomTrolleyBarcode` bepaalt de algemene verplichting en `TrolleyBarcodeMaxLength` begrenst de toegestane invoer. Vervolgens berekent Florisoft het karnummer met de strategieën uit `TrolleySequenceStrategies`. `DefaultTrolleyId` kan daarbij een vast nummer aan iedere nieuwe kar toevoegen. Met `AllowedWorkingDays` bepaalt u op welke dagen karren mogen worden geregistreerd. Valt de actuele dag daarbuiten, dan gebruikt Florisoft de eerstvolgende toegestane werkdag.

Na het opslaan voert Florisoft de acties uit `AdditionalActions` uit, bijvoorbeeld de registratie van een slotplaat. Voor een hub bepaalt `RegisterTrolleyOnInvoice` of de kar ook op de fustfactuur wordt gezet. Daarna stuurt `CreateNewTrolleyAndOpenDetails` de medewerker rechtstreeks naar de nieuwe kar of terug naar het karoverzicht.

Wilt u een nieuwe kar bij een gewone klantorder als fustregel op de eigen order registreren? Zet dan onder `TrolleyHandling → NewTrolley` zowel `RegisterTrolleyOnInvoice` als `RegisterTrolleyOnInvoiceForCustomerOrders` aan. Voor hubkarren blijven de ingestelde fustinstellingen van de hub gelden. Met `RegisterExtraElementsOnInvoice` kunnen ook extra fustelementen op de factuur worden geregistreerd. Stem de factuurinstellingen voor karren en dozen af om dubbele regels te voorkomen.

Tijdens het opbouwen kunnen extra platen, rekken of andere fustelementen nodig zijn. De medewerker kan alleen kiezen uit `ValidPackagingCodesForExtraTrolleyElements`. Als `RegisterExtraElementsOnInvoice` actief is, worden deze aantallen ook op de factuur geregistreerd. Wanneer een verwijderactie alle inhoud van een kar haalt, bepaalt `RemoveEmptyTrolley` of de lege kar zelf eveneens uit de order verdwijnt.

### ProductHandling en PutOnTrolley

In het kardetail bepaalt `AvailableProductDetails` welke informatie een medewerker bij een product ziet en in welke volgorde die gegevens verschijnen. `ShowSearchBox` voegt een zoekveld toe aan de op-te-bouwen lijst en `AvailableOrderItemFilterOptions` bepaalt welke aanvullende filters daar kunnen worden gebruikt.

Bij een handmatige registratie bepaalt `ToProcessQuantityMode` of de medewerker aantallen in colli, stelen of bossen verwerkt. Als `ShowAdvancedProductDetails` actief is, opent een uitgebreider zet-op-kar-scherm waarin een orderregel kan worden aangepast of gesplitst. De fustcode kan daar alleen worden gewijzigd naar een waarde uit `AllowedPackagingCodesForTrolleyItems`.

Voor scanregistratie kiest u met de `ValidBarcodeDecodeOptions` onder `ProductHandling` welke product- en doosbarcodes geldig zijn. `ShowProductDetailsOnScan` bepaalt of na de scan eerst het detail wordt geopend. Voordat Florisoft het item op de kar zet, worden de controles uit `EnabledOrderLineValidationOptions` uitgevoerd. Na een geslaagde plaatsing kunnen de handelingen uit `EnabledAdditionalActions` volgen, bijvoorbeeld het registreren van de barcode als verwerkt.

Wanneer de werkwijze met een productscan moet beginnen, activeert u `AllowReverseLoading`. De medewerker scant dan eerst het product en bevestigt daarna de juiste kar. Om daarbij ook producten op complete karren te kunnen plaatsen, activeert u daarnaast `AllowReverseLoadingOnCompletedTrolleys` onder `Apps → Logistics → Packing → TrolleyLoading → ProductHandling → PutOnTrolley`. Voor externe KOWADI-barcodes legt `ExternalBarcodePrefixes` vast welke voorvoegsels worden herkend. Als zo'n scan een nieuwe externe doos aanmaakt, gebruikt Florisoft de fustcode uit `DefaultExternalPackagingCode`.

### Labels en add-ons

Het label van een nieuwe kar wordt ingericht onder `TrolleyHandling → NewTrolley → TrolleyLabel`. Met `PrintUseOriginalHub` kiest u of het label de hub van de actuele order gebruikt. In de onderliggende categorie `Printer` schakelt `IsActive` de print in. `TrolleyPrinterName` bepaalt waar het label wordt afgedrukt en `TrolleyPrintLayout` welke lay-out daarvoor wordt gebruikt.

Voor een afgeronde kar gebruikt u `TrolleyHandling → CompleteTrolley → CompleteTrolleyLabel → Printer`. Ook hier schakelt `IsActive` de afdrukfunctie in. `CompleteTrolleyPrinterName` verwijst naar de printer en `CompleteTrolleyPrintLayout` naar de karklaarlijst- of stickerlay-out.

Aanvullende usecases worden niet alleen via het karactiemenu beschikbaar gemaakt. Onder `Addons` bepaalt `EnableAddons` welke integraties TrolleyLoading mag starten. Voeg bijvoorbeeld `ExceptionRegistration` toe om afwijkingen bij orderregels vast te leggen en `AdressLabel` om vanuit de actieve klant of hub een adreslabel af te drukken. Voor deze onderdelen moeten ook de benodigde licenties aanwezig zijn.

Meer informatie over het instellen en toewijzen van policies vindt u in de [handleiding Policy Management](../../../../BASIS/Policy%20Management/Handleiding%20Policy%20Management%20NL.md).

## Veelgestelde vragen

**Waarom zie ik een order niet?**

Controleer de gekozen datum en zoekfilters. Controleer daarna `FilterOptions`, `ExcludedOrderNumbers`, `ExcludedCustomerCodes`, de voorraad- en afdelingsfilters en `FilterByDefaultTrolleyLocations`. Controleer als het locatiefilter actief is eerst de karlocatie op de orderkop (`ORDERKOPA.KARLOCATIE`). Is die leeg, controleer dan de standaard karopbouwlocatie van de debiteur (`DEBITEUR.DEFKARLOC`). De geldende locatie moet in de lijst van de actieve situatie staan. Controleer ook bij de gebruikte fustcode via **Tabellen → Artikelen → Fustgegevens → Fustsoorten → Logistiek** of **Toon in Karopbouw** is aangevinkt. Staat deze optie uit, dan worden orderregels met dit fust niet onder **Op te bouwen** getoond, ook wanneer er geen appfilters actief zijn. Een order zonder zichtbare op te bouwen regels wordt niet getoond.

**Waarom kan ik geen nieuwe kar aanmaken?**

Controleer of `ValidTrolleyPackagingCodes` minimaal één geldige fustcode bevat. Controleer bij een eigen barcode ook `RequireCustomTrolleyBarcode`, `TrolleyBarcodeMaxLength` en of de barcode al binnen de order wordt gebruikt.

**Waarom wordt mijn scan niet herkend?**

De toegestane decoders worden per scherm ingesteld. Controleer daarom de `ValidBarcodeDecodeOptions` van `OrderOverview`, `TrolleyHandling` of `ProductHandling`, afhankelijk van waar u scant.

**Waarom kan ik een product niet op de kar zetten?**

Lees de getoonde validatiemelding. Het product kan al volledig zijn opgebouwd, de barcode kan al verwerkt zijn, het item kan buiten de ingestelde voorraad of afdeling vallen of niet bij de actieve order horen. Controleer `EnabledOrderLineValidationOptions`.

**Waarom zie ik een karactie niet?**

Controleer `AvailableTrolleyActions`. Voeg voor **CMR afdrukken** de optie `PrintCMR` toe en controleer of de CMR-printer, lay-out en timer zijn ingericht. Voor **Adreslabel afdrukken** moet bovendien de juiste licentie actief zijn en moet `EnableAddons` de add-on `AdressLabel` bevatten.

**Waarom wordt geen label afgedrukt?**

Controleer of `IsActive` aanstaat en of de printernaam en lay-out in de juiste labelcategorie zijn ingesteld. Een mislukte nieuwe-karprint maakt de kar wel aan; gebruik daarna **Karsticker herprinten**.

**Hoe herstel ik een product dat op de verkeerde kar staat?**

Verwijder het afzonderlijke item, gebruik de correctiemodus voor meerdere scans of kies **Kar leegmaken** wanneer de volledige inhoud opnieuw moet worden verdeeld.

**Kan ik een complete kar nog openen?**

Complete karren blijven tijdelijk zichtbaar. De periode wordt bepaald door `CompletedTrolleyVisibleFromDays`.
