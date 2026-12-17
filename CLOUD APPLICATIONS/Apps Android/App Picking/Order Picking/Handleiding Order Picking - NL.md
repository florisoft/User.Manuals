![Florisoft logo](https://raw.githubusercontent.com/florisoft/User.Manuals/main/fslogo.png)

# Handleiding – Order Picking (Picking App)

## Inleiding

Met **Generiek orderpicken** verwerkt een magazijnmedewerker werkopdrachten op een mobiel apparaat. De app begeleidt de gebruiker bij het verkrijgen van een werkopdracht, het verzamelen en registreren van artikelen en het afronden van de opdracht.

De workflow wordt volledig door policies ingericht. Daardoor kan Florisoft automatisch een werkopdracht toewijzen of de medewerker zelf laten kiezen. Ook kan een pick met een knop, een controlescan, per kolli of in deelhoeveelheden worden geregistreerd.

Deze handleiding beschrijft de gebruikersstappen en licht bij iedere stap direct toe welke policies het gedrag bepalen.

---

## Licentievereisten en benodigdheden

Voor Order Picking zijn minimaal nodig:

- toegang tot de Florisoft **Picking App**;
- toegang tot de usecase `Logistics.Picking.OrderPicking`;
- een geldige medewerker;
- een scanner of camera voor de scanflows;
- beschikbare werkopdrachten en voorraden;
- voor printacties: een ingestelde printer, lay-out en een bereikbare Job Agent;
- voor aanvullende acties: de bijbehorende licenties.

De policy `UseCaseKind` bepaalt welke picking-usecase wordt gestart. Selecteer `GenericPicking` voor de workflow in deze handleiding. De andere beschikbare waarde is `PalletPicking`; `Unknown` start geen bruikbare Order Picking-flow. Als geen afwijkende waarde is ingesteld, is `GenericPicking` de standaard.

## Waar vindt u de policies?

Open in de Backoffice het **constantenscherm** en ga via **Systeem → Users → Policy Beheer** naar **Apps → Logistics → Picking**. De onderliggende groepen **Packing List**, **Instruction Scan**, **Alternative Location** en **Order Picking** bevatten de instellingen voor de betreffende processtappen.

Meer informatie over het maken, koppelen en prioriteren van policies staat in de [handleiding Policy Management](https://github.com/florisoft/User.Manuals/blob/main/BASIS/Policy%20Management/Handleiding%20Policy%20Management%20NL.md).

> Een lege policywaarde kan terugvallen op een bestaande Backoffice-instelling of op standaardgedrag. Test een gewijzigde inrichting daarom eerst met een aparte testpolicy en een representatieve werkopdracht.

---

## Het orderpickproces in het kort

1. Open **Generiek orderpicken** en identificeer de medewerker.
2. Kies eventueel één of meer medewerkersgroepen.
3. Accepteer de automatisch toegewezen werkopdracht of kies zelf een opdracht.
4. Controleer het overzicht en activeer de werkopdracht.
5. Ga naar de getoonde locatie en scan het artikel of de drager.
6. Controleer de details en registreer de pick volgens de ingestelde methode.
7. Verwerk zo nodig een alternatieve locatie of afwijking.
8. Herhaal dit totdat alle artikelen zijn verwerkt.
9. Rond de werkopdracht af.
10. Voer eventueel aanvullende acties uit en sluit de opdracht.

---

## Stap 1 – De app en medewerkerscontext starten

Open in Florisoft de Picking App en kies **Generiek orderpicken**. Als nog geen medewerker bekend is, vraagt Florisoft eerst om identificatie. Alle scans, claims en pickacties worden daarna aan deze medewerker gekoppeld.

Afhankelijk van de inrichting kan de gebruiker één of meer medewerkersgroepen selecteren. De gekozen groepen worden in de gebruikersstatus bewaard en bij een volgende sessie opnieuw gebruikt. Ze bepalen welke werkopdrachten Florisoft mag aanbieden.

De medewerkersgroepen in de app zijn de **verkopersgroepen** uit de Backoffice. Maak of wijzig deze groepen in het constantenscherm bij **Verkopergroep**. Leg daar de groepcode en groepsnaam vast en voeg de verkopers/medewerkers toe die tot de groep behoren. De app haalt voor de aangemelde medewerker alleen de groepen op waaraan deze medewerker is gekoppeld.

Bij het aanmaken of uitleveren van pickorders bepalen twee Backoffice-policies welke groep op de werkopdracht wordt vastgelegd:

- `Backoffice_Logistics_Pickorders_Entry_ShowUserGroup` toont het veld **Verkopersgroep** in het pickorder-invoerscherm;
- `Backoffice_Logistics_Pickorders_Entry_DefaultUserGroup` vult in dat veld standaard de ingestelde verkopersgroep in. Deze standaard werkt alleen wanneer `Backoffice_Logistics_Pickorders_Entry_ShowUserGroup` is ingeschakeld.

De gekozen groep wordt op de werkopdracht opgeslagen. Selecteert de picker in de app één of meer groepen, dan worden alleen werkopdrachten met één van die groepen geladen. Als geen groep is geselecteerd, past de app geen groepsbeperking toe. Gebruik een standaardgroep daarom vooral om nieuwe werkopdrachten consequent aan de juiste ploeg of afdeling toe te wijzen; de koppeling van medewerkers aan die groep bepaalt vervolgens wie deze groep in de app kan kiezen.

### Werkopdrachten per debiteur en locatiecluster

Wilt u pickopdrachten per magazijngebied verdelen, koppel dan in het constantenscherm bij **Cluster** de gewenste **Verkopersgroep** aan ieder locatiecluster. Zorg dat de betrokken locaties aan het juiste cluster zijn gekoppeld en dat de medewerkers aan de betreffende verkopersgroep zijn verbonden.

Schakel `Pickorders_Entry_ShowOrderingMethod` in om de keuze voor de uitleverwijze te tonen. Kies bij **Uitleveren via PDA** voor **1 order per debiteur - cluster**. Florisoft groepeert de geselecteerde regels per debiteur en locatiecluster en neemt de verkopersgroep van het cluster over op de nieuwe werkopdracht. Controleer de gemaakte opdrachten en hun groepen in de Order Picking-app.

De app toont alleen deze generieke flow wanneer `UseCaseKind` op `GenericPicking` staat. Is `PalletPicking` geselecteerd, dan start een andere usecase waarop deze handleiding niet van toepassing is.

---

## Stap 2 – Beschikbare werkopdrachten bepalen

Voordat de picker een opdracht ziet, beperkt Florisoft de beschikbare werkzaamheden op datum, voorraad en beschikbaarheid.

De policies `OrderDateFrom` en `OrderDateTo` bepalen het toegestane datumbereik ten opzichte van de orderdatum. Wanneer hiervoor geen policywaarde is ingevuld, kan Florisoft terugvallen op de bestaande pickorderdatuminstellingen uit de Backoffice.

Met `AvailableStocks` stelt u in uit welke voorraden pickitems mogen worden geladen. Bij een lege policy kan de bestaande lijst met pickordervoorraden worden gebruikt. Controleer deze selectie zorgvuldig: een werkopdracht kan ontbreken wanneer de bijbehorende voorraad niet is toegestaan.

Wanneer `UseLogisticParcels` actief is, betrekt Florisoft logistieke partijen bij de beschikbaarheidscontrole. `RemoveLogisticParcelWhenZero` bepaalt vervolgens of zo'n logistieke partij wordt verwijderd zodra de resterende hoeveelheid nul is. Deze laatste instelling kan terugvallen op de bestaande systeeminstelling.

De systeeminstelling `IniSettings_FSSystem_Pickorder_PakstatusMoetWordenGepakt` bepaalt of een pickorder de status **Moet worden gepakt** krijgt. Bij de standaardwaarde `true` wordt deze status ook gezet bij normaal uitleveren en printen. Daardoor kunnen workorders ontstaan voor orders die niet via de PDA uitgeleverd moeten worden. Zet de instelling uit wanneer workorders uitsluitend via **Uitleveren via PDA** mogen worden aangemaakt. Zonder de juiste pakstatus kan een opdracht ontbreken in het werkopdrachtenoverzicht.

Met de Backoffice-policy `Backoffice_Logistics_Pickorders_Entry_ShowOnlyForPDADelivery` bepaalt u of in het pickorder-invoerscherm de keuze **Alleen uitleveren via PDA** zichtbaar is. Schakel deze policy alleen in wanneer planners bij het invoeren expliciet moeten kunnen vastleggen dat een pickorder voor uitlevering via de PDA bestemd is. De policy maakt de keuze zichtbaar; zij wijzigt geen al ingevoerde pickorders.

Standaard toont Florisoft bij het openen van een pickorder eerst het invoerscherm. Daar kan de planner de looproute en, wanneer deze keuze beschikbaar is, de verkopersgroep nog wijzigen. Is voor een pickorder al een looproute ingesteld, dan kunt u met `Backoffice_Logistics_OrderPick_InputNotRequiredWhenSet_WalkingRoute` dit invoerscherm overslaan. Schakel deze Backoffice-policy in wanneer planners de vooraf ingestelde route willen behouden en direct met de pickflow willen doorgaan. Zonder looproute blijft het normale invoerscherm beschikbaar.

`PickOrderSplitStrategy` bepaalt hoe een benodigde hoeveelheid over beschikbare unieke dragers wordt verdeeld:

- `SmallestCarriersFirst` gebruikt eerst de kleinere beschikbare dragers en is het standaardgedrag;
- `FullCarriersFirstThenRemainder` gebruikt eerst volledige dragers en verwerkt daarna het restant.

Deze verdeling beïnvloedt welke locatie en unieke drager bij een pickitem worden aangeboden.

---

## Stap 3 – Een werkopdracht verkrijgen

De policy `WorkOrderAssignmentStrategy` onder **Apps → Logistics → Picking → Order Picking** bepaalt hoe de picker een werkopdracht krijgt.

### Automatische toewijzing

Bij `Automatic` reserveert Florisoft automatisch een passende opdracht op basis van de medewerkersgroepen. Dit is de standaardstrategie.

Op het scherm **Overzicht** ziet de picker onder andere:

- het werkopdrachtnummer;
- de transporteur of drager, indien van toepassing;
- het totale aantal picks;
- de aantallen kolli, dozen en stelen;
- de klant- en ordernummers;
- eventuele order- en pickinstructies.

### Export klaarmaken

Wanneer voor een verkooporder met een bijbehorende **orderkop** **Export klaarmaken** is aangevinkt, toont de Picking App bij die order een waarschuwing met **Export klaarmaken**. De picker ziet deze instructie in het werkopdrachtoverzicht en bij de betreffende pickregel.

> **Let op:** Zonder bijpassende orderkop verschijnt deze melding niet.

De melding is gekoppeld aan de individuele order. Zet het vinkje daarom bij het aanmaken of wijzigen van de verkooporder; het vinkje bij de debiteur is hoogstens een standaardwaarde voor nieuwe orders en wijzigt bestaande orders niet.

Controleer de gegevens en tik op de knop met de **pijl** om de werkopdracht te activeren. Door de medewerkersgroepen te wijzigen vraagt de gebruiker een opdracht voor de nieuwe selectie op. Gebruik **Verversen** wanneer deze knop op het scherm wordt getoond.

### Handmatige toewijzing

Bij `Manual` opent eerst het scherm **Werkopdrachten**. De gebruiker kan de lijst op medewerkersgroep filteren en ziet per opdracht het werkopdrachtnummer, het totale aantal kolli en de resterende tijd tot vertrek.

1. Tik op de gewenste werkopdracht.
2. Tik op **Bevestig**.
3. Controleer het overzicht.
4. Tik op de knop met de **pijl** om de opdracht te activeren.

`WorkOrderUrgencyThreshold` bepaalt wanneer de vertrektijd als urgent wordt weergegeven. De standaardgrens is 30 minuten. Zodra de resterende tijd binnen deze grens valt, krijgt de opdracht een opvallende urgentiemarkering.

De Backoffice-policy `Backoffice_Logistics_OrderPick_AuthorizeInvoiceHeaderUrgent` maakt in het pickorderscherm de knop **Werkopdracht prioriteit** beschikbaar. Een bevoegde gebruiker kan hiermee de prioriteitsmarkering van de `XORDERKOP` aanpassen. Deze markering wordt in de app als urgente werkopdracht weergegeven en opdrachten met prioriteit worden vóór niet-prioritaire opdrachten gesorteerd. `WorkOrderUrgencyThreshold` bepaalt vervolgens of de resterende vertrektijd de urgentiegrens heeft overschreden en daarmee hoe opvallend de urgentie wordt getoond.

Om de inhoud en voortgang van een werkopdracht te bekijken, opent u in het pickorderscherm onder **PDA Picken** de knop **Werkopdracht prioriteit** en selecteert u de werkopdracht. Onderaan verschijnen de bijbehorende pickorders met onder meer de productomschrijving, het te picken en gepickte aantal en de status **Gedaan** of **Niet gedaan**. Selecteert u een andere werkopdracht, dan verandert het overzicht mee.

### Handmatige verwerkingsvolgorde

Wilt u automatische werkopdrachten in een zelf bepaalde volgorde laten toewijzen, stel dan `AutomaticWorkOrderAssignmentOrder` in op `Sequence`. De standaardwaarde `UrgencyAndDeparture` behoudt de bestaande volgorde op spoed en vertrektijd.

Open bij `Sequence` in Backoffice **Werkopdracht prioriteit** en sorteer de lijst op **Volgorde**. Selecteer één of meer werkopdrachten en gebruik de pijlen om deze één positie, naar boven of naar onder te verplaatsen. Florisoft slaat de aangepaste volgorde op; bij automatische toewijzing krijgt de werkopdracht met de laagste volgorde voorrang.

De pijlen zijn alleen bruikbaar wanneer de lijst op **Volgorde** is gesorteerd en geen zoekfilter actief is. Buiten die situatie blijven de pijlen zichtbaar maar kunnen ze niet worden gebruikt. Bij deze volgordevariant zijn **Volgorde** en **Spoed** niet rechtstreeks bewerkbaar. Zet de policy terug op `UrgencyAndDeparture` wanneer u weer volgens de bestaande spoed- en vertreksortering wilt werken.

Met `Backoffice_Logistics_OrderPick_PriorityScreen_FilterOnlyDeliveredViaPDA` beperkt u het Backoffice-prioriteitsscherm tot pickorders die via de PDA worden uitgeleverd. Ingeschakeld houdt deze policy overige pickorders buiten dit overzicht. Gebruik de filter wanneer de prioriteiten op dit scherm uitsluitend voor de PDA-pickflow worden beheerd; anders kan een planner verwachten dat een bestaande pickorder ontbreekt.

Gebruik deze twee instellingen samen om inzicht en sturing te krijgen: de Backoffice-policy bepaalt of planners een opdracht handmatig als prioriteit mogen markeren; de Picking-policy bepaalt vanaf welk moment de vertrektijd extra aandacht vereist.

### Tijdelijke reservering

Een geclaimde opdracht blijft tijdelijk voor de medewerker gereserveerd. Wordt deze niet op tijd geactiveerd, dan geeft Florisoft de claim vrij. De gebruiker krijgt een melding en moet een nieuwe opdracht ophalen. Zo blijven verlaten opdrachten niet onnodig geblokkeerd.

### Verdeelstickers sorteren bij het printen

Stel de printvolgorde van verdeelstickers in via de policy `IniSettings_FSTeleverkoop_VerdeelstickerSortering`. Kies de gewenste sorteerwaarden, bijvoorbeeld `LocatieCode`, `Barcode_chrono` of `stickerVan`. Met `LocatieCode` kunt u de stickers op locatiecode sorteren.

---

## Stap 4 – De werkopdracht activeren en documenten printen

Na activering opent het scherm **Orderpicks**. De policy `ActivateWorkOrderAdditionalActions` bepaalt welke acties Florisoft direct tijdens de activatie uitvoert. De ondersteunde acties zijn `PrintPackingList` en `PrintPickItemLabels`; een lege lijst voert geen automatische actie uit.

### Printer kiezen met een QR-code

Wilt u de paklijst en pickorderstickers via een printersituatie naar de gewenste printers sturen, schakel dan onder **Order Picking** de policy `ActivateWorkOrderPrinterPrompt` in. Maak een policysituatie met een gekoppeld policyprofiel waarin de printers en lay-outs voor beide documenten zijn ingesteld. Zo kan de medewerker bij het activeren de gewenste printers kiezen.

Na het claimen van een werkopdracht tikt de medewerker op de **pijl** om deze te activeren. De app vraagt dan eerst om de QR-code van de printersituatie. Scan een FSQR-code met de naam van de situatie. Na een geldige scan wordt de situatie actief en wordt de werkopdracht geactiveerd. Ook als dezelfde situatie al actief is, kan de medewerker deze opnieuw scannen. De ingestelde printacties worden daarna uitgevoerd met de printers uit het policyprofiel.

Annuleert de medewerker de scan of bevat de QR-code geen printersituatie, dan wordt de werkopdracht niet geactiveerd; de bestaande claim blijft beschikbaar. De paklijst kan daarnaast als afzonderlijke actie bij het afronden worden geprint, zoals beschreven in stap 10.

### Pickorderstickers automatisch printen

Kies `PrintPickItemLabels` in `ActivateWorkOrderAdditionalActions` om na de eerste claim vanuit **Open** automatisch stickers voor de nog te verwerken pickitems van de werkopdracht af te drukken. Het hervatten van een al geclaimde werkopdracht verstuurt geen nieuwe automatische printopdracht. Na het vrijgeven en opnieuw claimen wordt de actie opnieuw uitgevoerd voor de dan nog resterende pickitems. Richt vooraf onder **Order Picking → PickItemLabelPrintSettings** de volgende policies in:

- `PickItemLabelPrinter`: de printer voor pickorderstickers;
- `PickItemLabelLayout`: de lay-out voor pickorderstickers.

Standaard respecteert Florisoft de instelling **PreventLabelPrinting** van de debiteur. Staat deze instelling aan voor alle debiteuren in de werkopdracht, dan wordt geen printopdracht voor pickorderstickers verstuurd en wordt de werkopdracht wel geactiveerd. Schakel `PrintLabelsForAllCustomers` alleen in wanneer pickorderstickers altijd moeten worden geprint, ook voor debiteuren waarbij stickers printen is uitgeschakeld.

Na een geslaagde verzending toont Florisoft de gebruikelijke melding dat de printopdracht naar de ingestelde printer is gestuurd. Deze melding bevestigt dat de opdracht is verzonden, niet dat de stickers fysiek uit de printer zijn gekomen. Controleer daarom bij een nieuwe of gewijzigde printer altijd een testwerkopdracht. Voor een onbekende of onbereikbare printer is niet altijd een afzonderlijke melding beschikbaar.

### Paklijst automatisch printen

Voor automatisch printen moeten de policies onder **Packing List** correct zijn ingericht:

- `PrinterName` bevat de printer;
- `ReportName` bevat de paklijstlay-out en wordt gekozen uit de beschikbare paklijstlayouts;
- `Enabled` schakelt het afdrukken van paklijsten in of uit;
- `GroupPickItemsForPackingListType` bepaalt hoe de regels worden gegroepeerd.

Met `Customer` worden de regels per debiteur gegroepeerd. Dit is de standaard. Met `CustomerOrderName` groepeert Florisoft per debiteur én ordernaam.

De Job Agent moet bereikbaar zijn om de printopdracht naar de printer te sturen. Ontbreekt een printer of lay-out of mislukt de printopdracht, dan toont Florisoft een melding. Controleer deze melding voordat het fysieke pickproces begint.

We raden de [FSQR-configuratie voor de paklijst](../../../../BASIS/FSQR/Handleiding%20FSQR%20-%20NL.md#paklijst-van-order-picking) aan. Zo bepaalt u per orderregel welke gegevens Final Outbound Check kan uitlezen.

### Printen bij Uitleveren via PDA

Bij **Uitleveren en printen via PDA** print Florisoft standaard de paklijst en pickorderstickers als de printer- en lay-outinstellingen correct zijn ingericht. Deze Backoffice-policies bepalen per documenttype of printen in deze flow is toegestaan:

- `Backoffice_Logistics_OrderPick_AllowedToPrintPackingListToPDA`: zet uit om de paklijst in deze PDA-flow niet te printen.
- `Backoffice_Logistics_OrderPick_AllowedToPrintStickersToPDA`: zet uit om de stickers in deze PDA-flow niet te printen.

---

## Stap 5 – De picklijst lezen

Iedere artikelregel toont de informatie waarmee de picker het juiste product en de juiste locatie herkent. De standaardregel bevat onder andere productfoto, omschrijving, locatie, klant, ordernummer, hoeveelheid, partijkenmerken, partijsuffix, unieke drager en eventuele instructies.

Als voor de partij een woord beschikbaar is, toont de pickregel dit als extra herkenning onder de productomschrijving. De productomschrijving blijft zichtbaar. Met `StockItemWordReferenceKind` stelt u in hoe het partijwoord wordt opgezocht.

De policy `LocationDisplayType` bepaalt welke locatie-informatie wordt getoond:

- `LocationCode` toont de locatiecode en is de standaard;
- `LocationDescription` toont de locatieomschrijving.

### Volgorde van de pickitems

De lijst met nog te verwerken pickitems volgt de ingestelde printvolgorde van de verdeelstickers. Zo kan de picker de stickers in dezelfde volgorde gebruiken als de regels in de app. Een gekoppelde looproute gaat niet vóór deze sorteervolgorde.

De bestaande instelling voor het overslaan van de verdeelstickersortering kan de sortering uitschakelen; in dat geval is dezelfde volgorde als de stickers niet gegarandeerd.

`StockItemIdentifier` bepaalt welk partij-identificatienummer zichtbaar is. Beschikbare waarden zijn `None` (standaard), `StockItemNr` en `VStockItemNr`.

Met `StockItemWordReferenceKind` bepaalt u hoe Florisoft het partijwoord uit de tabel `WOORDEN` opzoekt. `ParcelID` gebruikt het partijnummer, `VParcelID` het V-partijnummer en `Unknown` gebruikt geen vastgelegde referentiemethode.

### Verwerkte pickitems bekijken

Gebruik de weergave **Verwerkt** om de reguliere pickitems te controleren die tijdens de actieve werkopdracht al zijn geregistreerd. Tik op de schakelaar boven de lijst om tussen de open en verwerkte weergave te wisselen. De verwerkte weergave gebruikt dezelfde lijstindeling als de open lijst en toont alleen afgeronde items; het meest recent geregistreerde item staat bovenaan.

Een afgerond item blijft in **Verwerkt** zichtbaar, ook wanneer de voorraad op is of de logistieke partij is verwijderd. De getoonde locatie komt uit de geregistreerde pick of orderregel. Door deze weergave te openen wordt dus geen afwijking wegens ontbrekende voorraad geregistreerd.

U kunt een open pickitem blijven scannen terwijl **Verwerkt** zichtbaar is. Florisoft volgt dan de normale pickflow; u hoeft niet eerst terug te schakelen. Open een afgerond regulier pickitem om de details te controleren. De afgeronde pickregistratie kan op dit scherm niet worden gewijzigd.

Bij een geregistreerde afwijking toont het verwerkte item de werkelijk afgeronde hoeveelheid. Een openstaande afwijking wordt afzonderlijk getoond en is niet in die afgeronde hoeveelheid opgenomen.

### Inhoud en volgorde van het detailscherm

Met de geordende lijst `PickItemDetails` bepaalt u welke aanvullende velden op het detailscherm verschijnen en in welke volgorde. Beschikbaar zijn:

- `Sku`: partijnummer of SKU;
- `Word`: partijwoord;
- `S1`, `S2`, `S3`, `S4` en `S5`: de sorteringskenmerken;
- `Color`: kleur;
- `PackagingCode`: fustcode;
- `PackagingUnit`: verpakkingseenheid (VE) van de orderregel;
- `TotalColliToPick`: het oorspronkelijke totaal aantal te picken kolli;
- `Remark`: opmerking;
- `ArticleNumber`: artikelnummer.

Een beschikbare `Remark` verschijnt standaard in **Orderpicks** en **Details** en kan daarnaast via `PickItemDetails` als detailitem worden toegevoegd. In **Orderpicks** blijft de weergave beperkt tot twee regels; een ellips geeft aan dat de tekst langer is. Open het pickitem om de volledige opmerking in **Details** te lezen. De handmatige orderregelopmerking (`OPMERKING`) heeft voorrang; is deze leeg, dan toont de app de webshopnotitie uit **Stock > Note** (`OPMERKING2`). Opmerkingen worden niet gecombineerd.

De standaardlijst bevat `Sku`, `Word`, `S1` tot en met `S5`, `Color` en `PackagingCode`.

Een informatiemarkering geeft aan dat een artikel over meerdere locaties of voorraadregels verdeeld kan zijn. De voortgang onder in het scherm toont hoeveel regels zijn verwerkt. Trek de lijst omlaag om de actuele werkopdracht opnieuw op te halen.

---

## Stap 6 – Een artikel picken

1. Ga naar de locatie die bij het artikel staat.
2. Controleer product, kenmerken, aantal en eventuele instructies.
3. Scan de barcode van de voorraadpartij of unieke drager.
4. Controleer het scherm **Details**.
5. Neem het aangegeven aantal.
6. Registreer de pick volgens de ingestelde methode.

De combinatie van drie policies bepaalt de bevestigingswijze:

- als `SplitOrderPicking` aan staat, voert de picker het aantal volledige kolli en een eventuele resthoeveelheid in;
- met `ScanPerUnitMode` kiest u hoe iedere kolli wordt gecontroleerd: `AllBarcodes` telt iedere scan, `PickItemBarcodes` accepteert alleen een passende pickitemsticker en `UniquePickItemBarcodes` accepteert zo'n sticker maar één keer. De app toont een teller en verwerkt het pickitem automatisch zodra het vereiste aantal kolli is gescand;
- kies `BarcodeQuantity` bij `ScanPerUnitMode` om per scan de hoeveelheid van de gescande partijbarcode te tellen. Richt de verkoopeenheid van `ScanCode`, `ScanCode2` en `ScanCode3` in via **Constanten → Systeem → Barcode verkoopeenheid** en zorg dat de bijbehorende partijinhoud is gevuld. De eerste scan vanuit het overzicht telt ook mee. Een scan die meer bevat dan nog nodig is, wordt geweigerd; scan dan een kleinere eenheid;
- met `PickedQuantityDisplayType` bepaalt u of de aantallen en scanvoortgang in `Stems` (stuks) of `Colli` worden getoond. Bij een onvolledig kolli kan de teller in colli gelijk blijven terwijl stuks worden bijgeteld;
- met `ConfirmPickWithScanMode` kiest u waarmee de picker het actieve artikel bevestigt: `StockItemBarcode` vereist een passende voorraadbarcode en `OrderItemBarcode` een passende pickitemsticker. Deze instelling wordt alleen gebruikt wanneer `ScanPerUnitMode` is uitgeschakeld;
- wanneer alle drie uit staan, bevestigt de picker met de knop met het **vinkje**.

`ScanPerUnitMode` en `ConfirmPickWithScanMode` staan standaard op `Disabled`. `SplitOrderPicking` gedraagt zich als uit wanneer geen waarde is ingesteld.

Gebruik bij voorkeur één hoofdvariant. `ScanPerUnitMode` heeft voorrang op `ConfirmPickWithScanMode`; combineer deze alleen wanneer de scan-per-kolli-flow bewust is getest. Test een combinatie met `SplitOrderPicking` altijd afzonderlijk, zodat de scherminstructie en de verwachte handeling voor de picker duidelijk blijven.

Na een geslaagde registratie verlaagt Florisoft de resterende hoeveelheid. Een volledig verwerkte regel verdwijnt uit de open picklijst en komt beschikbaar in **Verwerkt**. Als `RemoveLogisticParcelWhenZero` actief is, kan een gebruikte logistieke partij bij nul ook worden verwijderd; het verwerkte item blijft dan beschikbaar om te controleren.

---

## Stap 7 – Handmatig picken

De policy `AllowManualPicking` bepaalt of de gebruiker zonder werkende scan kan doorgaan. Deze instelling staat standaard uit.

Wanneer handmatig picken is toegestaan:

1. veeg over de betreffende artikelregel;
2. tik op het **handsymbool**;
3. bevestig dat het artikel handmatig wordt geregistreerd;
4. controleer het detailscherm;
5. bevestig de pick.

Na bevestiging van de pick registreert Florisoft op de orderregel dat je handmatig hebt gepickt. Bestaat de orderregel nog niet? Dan bewaart Florisoft de registratie bij de verdeling en neemt die bij het doorboeken automatisch over op de orderregel.

Gebruik deze mogelijkheid alleen wanneer de barcode ontbreekt of niet kan worden gescand. De picker blijft verantwoordelijk voor controle van artikel, locatie en hoeveelheid.

---

## Stap 8 – Een alternatieve locatie gebruiken

Een alternatieve locatie is beschikbaar wanneer `UseLogisticParcels` onder **Picking** is ingeschakeld. Staat deze policy uit, dan ontbreekt de locatieactie en opent lang indrukken de alternatieve locaties niet. `AllowAlternativeLocationSelection` onder **Alternative Location** bepaalt of de picker voorraad van een andere locatie mag selecteren. De standaardwaarde is aan. De actie is alleen zinvol wanneer het pickitem beschikbare logistieke voorraadregels bevat. Als `UseLogisticParcels` actief is en geen passende logistieke partij beschikbaar is, verwerkt Florisoft de resterende hoeveelheid automatisch als verdeelcontrole met de reden die in `ExceptionReasonMissingInventory` is ingesteld.

1. Houd de artikelregel ingedrukt, of veeg over de regel en tik op het **locatiesymbool**.
2. Bekijk de beschikbare alternatieve locaties.
3. Selecteer een voorraadregel. De app toont locatie, unieke drager en beschikbare hoeveelheid.
4. Tik op het **vinkje**.
5. Bevestig de gekozen locatie.
6. Controleer het detailscherm en registreer de pick.

Florisoft boekt de pick op de geselecteerde locatie en unieke drager. Wanneer `AllowAlternativeLocationSelection` uit staat, kan de gebruiker de alternatieve keuze niet bevestigen. Zijn er geen toewijsbare logistieke partijen, dan is er geen alternatieve locatie om te kiezen en wordt de resterende hoeveelheid volgens de hierboven beschreven verdeelcontrole verwerkt.

---

## Stap 9 – Afwijkingen verwerken

Wanneer onvoldoende voorraad beschikbaar is, kan Florisoft een verdeelcontrole aanmaken. `ExceptionReasonMissingInventory` bepaalt welke uitzonderingsreden daarvoor wordt gebruikt.

Als de Exception Registration-integratie en licentie beschikbaar zijn, kan de picker ook vanuit een pickitem een afwijking registreren. Dit kan zowel vanuit de nog te verwerken lijst als vanuit **Verwerkt** voor een al verwerkt pickitem:

1. veeg over de artikelregel;
2. tik op het **uitroepteken**;
3. kies een reden en vul de gevraagde gegevens in;
4. bevestig de afwijking.

Florisoft laadt daarna de werkopdracht opnieuw en past de nog te picken hoeveelheid aan. Bij een afwijking op een al verwerkt pickitem verlaagt Florisoft ook de geregistreerde gepickte hoeveelheid en, indien aanwezig, de inhoud van de gekoppelde dragers. Het pickitem blijft in **Verwerkt** zichtbaar met de gecorrigeerde hoeveelheid.

### Afwijking op een unieke drager

De policies onder **Alternative Location → Carrier Discrepancy** bepalen of een specifieke drager als afwijkend kan worden gemeld.

`AllowRegisterUniqueCarrierDiscrepancy` toont bij inschakeling de afwijkingsactie op een alternatieve voorraadregel. `UniqueCarrierDiscrepancyReasons` bevat de toegestane reden-ID's uit de keuzelijst. Beide instellingen zijn nodig voor een bruikbare flow.

1. Veeg over de voorraadregel.
2. Tik op het **uitroepteken**.
3. Selecteer een reden.
4. Bevestig de registratie.

Zonder geldige redenen toont Florisoft een melding en keert de gebruiker terug.

---

## Stap 10 – De werkopdracht afronden

Zodra alle regels zijn verwerkt, geeft Florisoft aan dat de werkopdracht kan worden afgerond.

De policy `FinalizationMethod` onder **Order Picking → Finalize Work Order** beschrijft twee varianten:

- `Scan`: de gebruiker scant de ingestelde afrondbarcode; dit is de standaard;
- `Manual`: de gebruiker rondt de complete werkopdracht met een knop af.

Florisoft controleert altijd of de werkopdracht pickitems bevat, volledig is en nog aan de actieve picker is toegewezen. Een onjuiste afrondbarcode wordt geweigerd en een opdracht met openstaande regels kan niet normaal worden voltooid.

### Afronden met een speciale instructiescan

De speciale instructiescan hoort bij het afronden van de werkopdracht. Zodra alle pickregels zijn verwerkt, scant de gebruiker de ingestelde instructiebarcode. Florisoft vergelijkt deze scan met de barcode die in de inrichting onder **Instruction Scan** is vastgelegd. Komt de barcode niet overeen, dan blijft de werkopdracht open en verschijnt een melding dat de barcode ongeldig is.

Bij een geldige scan rondt Florisoft eerst de werkopdracht af. Alleen wanneer dat lukt, voert Florisoft de bijbehorende instructie uit. In de inrichting kan worden gekozen voor:

- een paklijst printen;
- een productiebon printen;
- afhankelijk van het soort werkopdracht een paklijst of productiebon printen;
- geen extra printactie.

Zorg dat de instructiebarcode, de gewenste actie en de benodigde printer en lay-out vooraf zijn ingericht. Deze printactie bij het afronden staat los van automatisch printen bij het activeren van een werkopdracht, zoals beschreven in stap 4.

### Adreslabels automatisch printen

Om werkopdrachten direct van adreslabels te voorzien, kunt u na het afronden automatisch één adreslabel per klant laten printen. De app opent hiervoor niet het adreslabelscherm. Ook wanneer een klant meerdere pickregels heeft, wordt voor die klant één label verstuurd.

Schakel `PrintAddressLabels` in onder **Apps → Logistics → Picking → OrderPicking → FinalizeWorkOrder**. Voor het printen zijn de Address Label-licentie en een ingerichte printer en lay-out onder **Apps → Logistics → Shipping → AddressLabels → PrinterSetting** nodig. Zie de [handleiding Address Label](../../App%20Shipping/Adress%20Label/Handleiding%20Address%20Label%20-%20NL.md) voor de printerinrichting.

Moet de medewerker voor de adreslabels een printer kiezen, schakel dan ook `AddressLabelPrinterPrompt` in. Na het afronden vraagt de app om de QR-code van de printersituatie; na een geldige scan worden de labels naar die printer verstuurd. Zonder deze instelling gebruikt de app de ingestelde adreslabelprinter. Wordt de scan geannuleerd of mislukt het printen, dan blijft de werkopdracht afgerond. Controleer daarom de afdruk voordat u opnieuw print.

### Paklijstprinter via een policy-situatie kiezen

Wilt u bij het afronden per werksituatie een andere paklijstprinter gebruiken, zet dan `WorkOrderPrinterPrompt` onder **Order Picking → Finalize Work Order** aan. Deze policy staat standaard uit.

Bij het afronden vraagt de app dan eerst om de QR- of barcode van een policy-situatie te scannen. Richt in die situatie de gewenste paklijstprinter in. Na een geldige scan activeert Florisoft die situatie, rondt de werkopdracht af en stuurt de paklijst naar de printer uit die situatie.

> `Manual` is in de Order Picking-use-case beschreven, maar in de huidige gecontroleerde appcode wordt de werkopdracht nog via een afrondscan voltooid. Gebruik deze policywaarde pas wanneer de handmatige variant in de gebruikte appversie beschikbaar is.

Na een geslaagde afronding toont Florisoft een samenvatting. Per ordergroep staan daar de werkelijk gepickte aantallen. Producten waarvoor een exceptie is geregistreerd, staan uitsluitend onder de totalen van hun eigen ordergroep; andere producten worden daar niet als exceptie getoond. De exceptiehoeveelheid telt niet mee als gepickte hoeveelheid.

Tik op het **vinkje** om de opdracht te sluiten en een nieuwe werkopdracht te starten.

---

## Stap 11 – Extra handelingen uitvoeren

De policy `Addons_EnableAddons` onder **Order Picking → Add-ons** bepaalt welke extra handelingen na afronding worden aangeboden. Binnen Order Picking zijn de volgende waarden beschikbaar:

- `AdressLabel`: een adreslabel printen;
- `Returnables`: uitgaande retourverpakkingen registreren;
- `Photos`: foto's aan de werkopdracht toevoegen.

Een geselecteerde actie wordt alleen bruikbaar wanneer ook de bijbehorende licentie en integratie beschikbaar zijn. De algemene add-onwaarden `CMR` en `ExceptionRegistration` worden niet via deze Order Picking-lijst aangeboden.

Tik op een extra handeling om deze direct te openen; er volgt geen afzonderlijke knop **Bevestig**.

### Adreslabel printen

1. Open **Extra handelingen**.
2. Selecteer **Adreslabel printen**.
3. Volg de stappen om het label te printen.

### Retourverpakkingen registreren

1. Open **Extra handelingen**.
2. Selecteer **Retourverpakkingen registreren**.
3. Controleer of Returnables Outbound de juiste klant en order toont. Een eigen actieve sessie voor dezelfde klant en order wordt hervat; anders maakt de app één nieuwe sessie en batch aan.
4. Registreer de uitgaande fusten.
5. Kies **Gereed** om de telling direct volgens de Returnables-policies te verwerken, de sessie te sluiten en terug te keren naar Order Picking.

Wilt u stoppen zonder de telling te verwerken, kies dan **Annuleren**. Bij **Nee** blijft u in de telling. Bij bevestiging verwijdert de app de ingevoerde batchregels, stopt de sessie en keert terug naar Order Picking zonder fustaantallen administratief te verwerken.

### Foto's maken en bewaren

Volg de gedeelde [handleiding Foto's maken en beheren](../../Additional%20actions/Photos/Handleiding%20foto%27s%20maken%20en%20beheren%20-%20NL.md). De foto's worden gekoppeld aan de actieve werkopdracht. Keer daarna terug naar de samenvatting en tik op het **vinkje** om de werkopdracht definitief te verlaten.

---

## Meldingen en oplossingen

### Er zijn geen werkopdrachten

- Controleer de medewerkersgroepen.
- Controleer of de juiste verkopersgroep op de werkopdracht staat en of de medewerker aan deze groep is gekoppeld.
- Controleer `Backoffice_Logistics_Pickorders_Entry_ShowUserGroup`, `Backoffice_Logistics_Pickorders_Entry_DefaultUserGroup` en `IniSettings_FSSystem_Pickorder_PakstatusMoetWordenGepakt`.
- Controleer `OrderDateFrom`, `OrderDateTo` en `AvailableStocks`.
- Controleer of `UseLogisticParcels` past bij de gebruikte voorraadflow.
- Tik op **Verversen** en vraag de planner of er beschikbare opdrachten zijn.

### De reservering is verlopen

De werkopdracht is niet op tijd geactiveerd en weer vrijgegeven. Haal een nieuwe opdracht op en activeer deze binnen de beschikbare claimtijd.

### De barcode wordt niet herkend

- Controleer of u de juiste voorraadpartij of drager scant.
- Controleer of het artikel bij de actieve werkopdracht hoort.
- Controleer de locatie en de ingestelde bevestigingsmethode.
- Gebruik alleen indien toegestaan handmatig picken of een alternatieve locatie.

### Er is onvoldoende voorraad

Controleer de locatie en unieke drager. Kies indien beschikbaar een alternatieve locatie of registreer een afwijking. Controleer ook of `ExceptionReasonMissingInventory` correct is ingericht.

### Printen werkt niet

Controleer of automatisch printen bij het activeren is ingeschakeld en of de juiste actie is gekozen. Voor pickorderstickers controleert u `PrintPickItemLabels`, `PickItemLabelPrinter`, `PickItemLabelLayout` en de bereikbaarheid van de Job Agent. Worden stickers bij **Uitleveren via PDA** ten onrechte wel of niet opnieuw geprint, controleer dan `Backoffice_Logistics_OrderPick_AllowedToPrintStickersToPDA`. De melding dat een opdracht naar een printer is gestuurd bevestigt alleen de verzending; controleer bij een nieuwe of gewijzigde printer altijd het fysieke resultaat. Voor een paklijst controleert u de printer en lay-out, of printen vanaf de PDA is toegestaan en welke paklijstgroepering is gekozen. Controleer bij printen na de afrondscan ook de ingestelde instructiebarcode en de daaraan gekoppelde printactie. Is de scan voor een printer-policy verplicht, controleer dan ook `WorkOrderPrinterPrompt` en de QR- of barcode van de policy-situatie.

### Een extra handeling is niet beschikbaar

Controleer de bijbehorende licentie en de vereiste integratie. Controleer voor foto's ook de policies, opslaglocatie en toegangsrechten volgens de [handleiding Foto's maken en beheren](../../Additional%20actions/Photos/Handleiding%20foto%27s%20maken%20en%20beheren%20-%20NL.md).

---

## Belangrijk voor een correcte inrichting

- Gebruik `GenericPicking` als `UseCaseKind` voor deze workflow.
- Kies één duidelijke pickmethode en combineer `SplitOrderPicking`, `ScanPerUnitMode` en `ConfirmPickWithScanMode` niet zonder een bewuste test.
- Test de beschikbare voorraden, dragerverdeling en locatieweergave met werkelijke magazijngegevens.
- Test iedere printer, lay-out en instructiebarcode voordat de policy in productie wordt gebruikt.
- Leg tekorten vast als afwijking en niet als volledig gepickt.
- Test de afrondmethode en alle add-ons met dezelfde rechten en licenties als de eindgebruiker.
