<img src="../../fslogo.png" alt="Florisoft-logo">

# Florisoft Manual Order List Connection Client

The order list connection lets you, as a buyer, retrieve a supplier’s assortment and send orders back. This manual covers setup and daily use on the **client side**, using the **Florisoft webservice between two Florisoft systems**. Floriday and other connection types use different settings.

For the other side of the connection, use the [server manual](../Server%20Order%20List%20Component/Manual%20Order%20List%20Connection%20Server%20-%20EN.md).

## Table of contents

[Preparation](#preparation)<br>
[Configuring the supplier](#configuring-the-supplier)<br>
[Local order list and data import](#local-order-list-and-data-import)<br>
[Retrieving the assortment](#retrieving-the-assortment)<br>
[Test order and first use](#test-order-and-first-use)<br>
[Daily ordering and sending](#daily-ordering-and-sending)<br>
[Automatic processing](#automatic-processing)<br>
[Sending end customers](#sending-end-customers)<br>
[Additional workflow settings](#additional-workflow-settings)<br>
[Troubleshooting](#troubleshooting)<br>
[Daily checklist](#daily-checklist)

## Preparation

As the buyer, you retrieve an assortment into a local order list and send orders placed on it to the supplier. **Assortiment bijwerken** and **Bestellingen versturen** are separate actions. The combined timer can run them in sequence.

Ask your administrator to check the client license and your access to constants and order lists. The supplier must have configured the server side. Obtain the exact webservice URL, Userid and password. The Userid is usually your debtor number at the supplier; a separate login name requires server support.

Agree on local and external list codes, subcodes if applicable, weekday, order date, units, minimum quantities, pricing and end-customer communication. Local and external list codes do not have to match. Start with one list. Screen labels may differ between versions. The Dutch setting names below identify the corresponding controls in the Dutch interface.

## Configuring the supplier

|Step|Explanation|
|:--|:--|
|**1**|Open **Constants → Organs → Supplier data → Suppliers** and open or create the supplier.|
|**2**|Open **Webservice → General**, select **Florisoft** as the webservice type and enable **Activeren voor bestellijstkoppeling**.|
|**3**|Enter **URL**, **Userid** and **Wachtwoord** using the details supplied by the supplier.|
|**4**|Save and reopen the supplier. Run **Test Inloggen**. Resolve any login error first.|

**Activeren voor voorraadkoppeling** and **Binnenkomende voorraad** belong to the stock connection. Use them only when that workflow has also been agreed.

## Local order list and data import

|Step|Explanation|
|:--|:--|
|**1**|Open **Constants → Locations → Order lists → Order lists** and create or open the local list.|
|**2**|Enter **List code** and **Description** and check the day of the week. For automatic processing, it must match the external list.|
|**3**|Authorize the system users who need to work with the list and save it.|
|**4**|On the supplier, open **Webservice → Bestellijst koppeling**. In the updated constants layout, this is under **Partijen ontvangen**. Check the following options.|

|Setting|Check|
|:--|:--|
|**Inkoopprijzen overnemen**|Enabled: use the supplied purchase price. Disabled: use the supplied price as the basis for the local purchase price. Check which information the supplier provides.|
|**Verkoop Eenheid in bestellijst overnemen**|Check that the sales unit matches the supplier.|
|**Minimale aantallen en prijzen overnemen**|Use this for supplied minimum quantities and associated prices.|
|**Groepen overnemen**|Agree on importing article and product groups.|
|**Artikel importeren via Ex Artnr.**|Ask the administrator how supplier articles should be linked.|
|**Markering overnemen**|Custom marking codes must mean the same thing on both sides.|
|**Bestelpartijen zonder foto negeren**|When enabled, parcels without photos are not processed.|
|**S-Vink uit bij verwijderde bestelpartijen**|Check how visibility is handled for discontinued assortment.|
|**Verwijder bestelpartijen indien niet aanwezig**|May delete local parcels. Have the consequences reviewed first.|

Ask the administrator to check your sales price calculation, including **VerkPrijsLeverancierOvernemen** if applicable. A supplier price does not automatically become your sales price in every configuration.

To offer the local list on your own webshop, configure webshop access, opening hours and accessible debtors separately.

## Retrieving the assortment

|Step|Explanation|
|:--|:--|
|**1**|Open the **Order list** screen and select the intended local list and sublist if applicable.|
|**2**|Choose **Internet → [supplier] → Assortiment bijwerken**.|
|**3**|In **Bestellijst keuze**, select the correct external list if a choice appears. If only one list is available, this may happen automatically.|
|**4**|Check the code and description and confirm that the action will use the correct active local list.|
|**5**|Allow processing to finish. Answer the prompt to reorganize auction and product groups if you want to update that grouping.|
|**6**|Check article, description, characteristics, price, unit, pieces per package, minimum quantity and visibility.|
|**7**|In constants, open **Relaties** on the local order list. Check supplier, local and external list codes, subcodes and **Update Tijd**.|

Manual retrieval creates missing relations between local and external lists. Enable **Timer Active** only for relations that may be processed automatically.

With **BestellijstSyncZelfKiezen**, the actions **Assortiment bijwerken met keuze** and **Bestaand assortiment bijwerken** may be available. Use the first to select parcels and the second to update the existing assortment. A weekday filter may restrict the list selection.

## Test order and first use

Agree on a test first: sending creates or updates orders in the supplier’s system.

|Step|Explanation|
|:--|:--|
|**1**|Retrieve the assortment and place one small test order on a recognizable parcel.|
|**2**|Check debtor, quantity, pieces or packages, sales unit and order date.|
|**3**|Choose **Internet → [supplier] → Bestellingen versturen**. Check the external list and the confirmation of the active local list.|
|**4**|Read the result and check errors per order. Ask the supplier to check list, customer, date, quantity, unit and price.|
|**5**|For example, verify that 2 packages containing 20 pieces each are processed as 2 packages / 40 pieces using the agreed price basis.|
|**6**|If sending end customers, test one known end customer. Also agree on and test the change and cancellation procedure.|
|**7**|Enable automatic processing only after retrieval, sending and receipt have been checked.|

## Daily ordering and sending

|Step|Explanation|
|:--|:--|
|**1**|Open the correct local list and sublist. Check date or period and supplier.|
|**2**|Update the assortment or check the automatic update. Review new, changed, missing or deactivated parcels, prices and units.|
|**3**|Enter orders using the normal order list workflow. Check customer, order date, quantity, unit and minimum quantity.|
|**4**|Check that the parcel is configured for webservice sending and that the order meets the sending conditions.|
|**5**|Before sending, check the active list and period. **Bestellingen ophalen binnen de opgegeven periode** determines whether that period is used to select orders; other filters may also restrict the selection.|
|**6**|Choose **Internet → [supplier] → Bestellingen versturen**. Select the external list if needed and confirm the correct local list.|
|**7**|Read the message and review errors for each order. If uncertain, check receipt with the supplier before sending again.|

Selecting visible screen rows does not guarantee that only those orders will be sent. The active list, supplier connection and order filters determine processing.

|Result|Next action|
|:--|:--|
|**Bestellingen succesvol verzonden**|During first use and for unexpected results, also check receipt with the supplier.|
|**Niet alle orders verzonden**|Review errors per order; some orders may already have been processed.|
|**Er zijn geen bestellingen gevonden om te versturen**|Check list, sublist, period, sending conditions and already sent orders.|
|Timeout or connection error|First check whether orders were nevertheless received, then determine what still needs to be sent.|

**Zend Tijd is not a complete receipt confirmation.** It may also be updated after processing that produced individual order errors.

For changes, check **Verstuurde bestellingen overslaan**: this option filters orders already marked as sent. Do not assume deleting an order locally automatically cancels it externally. Agree with the supplier how to handle a correction that does not arrive.

## Automatic processing

|Step|Explanation|
|:--|:--|
|**1**|Open **Relaties** on the local order list. Check supplier, list codes and subcodes and enable **Timer Active** for the intended relations.|
|**2**|Check the weekday: automatic selection uses both the external list code and the day of the week.|
|**3**|Review **Timer alleen vandaag**. During automatic retrieval, the period is set to today; do not assume without checking that this restricts every sending operation to today.|
|**4**|Ask the administrator to choose the timer function and execution times using the table below.|
|**5**|For the separate functions, check **Timer schema ID**. For sending with a schedule other than Default, the supplier’s schedule must match.|
|**6**|Check **Timeout in seconde**; the default communication timeout is 80 seconds. Ask the administrator to assess any change.|
|**7**|Review **Bestellingen alleen versturen als deze op WebKlaar staan**. When enabled, this condition applies to timer sending.|
|**8**|Check **Email** for notifications and who follows them up. After the first run, check the update, sent orders and receipt.|

|Timer function|Purpose|
|:--|:--|
|**Bestellijstkoppeling**|Update the assortment first, then send orders.|
|**Bestellijstkoppeling bijwerken**|Update the assortment only.|
|**Bestellijstkoppeling versturen**|Send orders.|

Automatic processing does not show the same interactive messages as manual processing. Review timer and event logs daily; an email address does not replace these checks.

## Sending end customers

|Step|Explanation|
|:--|:--|
|**1**|Agree with the supplier on aggregated orders or orders per end customer. Without end-customer communication, local orders may be aggregated.|
|**2**|Under **Bestellijst koppeling** on the supplier, enable **Bestellijst de echte klantcode meesturen**.|
|**3**|Disable **Klantcode in opmerking meesturen** if the code must be linked to a debtor.|
|**4**|If needed, configure **Deze debnr meesturen naar de externe leverancier** on the local debtor with the associated option to send this number as the debtor number.|
|**5**|Ask the supplier to check direct linking for identical debtor numbers or mapping through external debtor settings. Send a test and check the receiving debtor.|

## Additional workflow settings

Ask the administrator to match these choices to the agreed workflow and test one change at a time.

|Setting|Consideration|
|:--|:--|
|**Automatisch bestellijst dag bepalen**|When determining the day from the sending period, select a single day.|
|**Orderdatum meesturen**|Check the received date and date conversions on both sides.|
|**Bestelling (eind)prijs sturen**|Coordinate with **Meegestuurde prijs overnemen** at the supplier.|
|**S-vink baseren op aanwezigheid van prijs**|A missing sales price may cause parcels to be hidden.|
|**S-vink ongemoeid laten bij het sturen van bestellingen**|Check whether visibility should be preserved during sending.|
|**BestelKoppelingBehoudDeActiv**|May keep previously deactivated parcels deactivated after retrieval.|
|**FlorisoftBestelKoppelMagZenden**|When enabled, filters orders on **Mag Zenden**.|
|**ActueleBestellingenVersturen**|Limits sending to current orders; transferring or Ctrl-B allocation may affect what is still sent.|
|**ClientDoetEerstCtrlB**|For Ctrl-B before the first sending operation; may exclude the initially allocated quantity from sending.|
|**Verstuurde bestellingen overslaan**|Filters orders already marked as sent; check the consequences for corrections.|

## Troubleshooting

|Problem|Check and next action|
|:--|:--|
|Supplier missing under Internet|Check order list connection activation, Florisoft type, client license and the relation with the active list.|
|Login fails|Check URL and login details. Ask the supplier to check webservice access, delivery block and availability.|
|No external lists|Have access and opening hours checked. Check local list, weekday and filters.|
|Articles missing|Check the supplier’s S checkbox and assortment, selection with choice and ignoring parcels without photos.|
|Sales price is empty|Check the supplied price, price source and your local sales price calculation.|
|Parcels disappear or become deactivated|Check source assortment and settings for deletion, S checkbox and preservation of the active status.|
|Manual processing works, timer does not|Check Timer Active, external code, weekday, timer execution and sending schedule.|
|No orders found|Check list, period, webservice sending, Mag Zenden, WebKlaar for the timer and skipping sent orders. Locked orders are not sent either.|
|Some orders are rejected|Review individual errors and coordinate receiving conditions. A rejection may affect the local active status of the parcel.|
|Wrong customer or date|Check end-customer communication, customer code mapping, Orderdatum meesturen and date conversions.|
|Unexpected quantities after Ctrl-B|Check process order and ask for ActueleBestellingenVersturen and ClientDoetEerstCtrlB to be reviewed.|
|Uncertain sending outcome|Check receipt first, then connection and logs. Determine which orders still need processing.|

Provide support with local and external list codes, supplier, time, period, affected parcel and error message. Do not share passwords.

## Daily checklist

- [ ] The correct list, sublist and date or period are selected.
- [ ] The assortment is updated and prices, units and minimum quantities have been checked.
- [ ] Orders meet the sending conditions.
- [ ] Individual sending results and uncertain receipts have been checked.
- [ ] Timer execution and notifications have been reviewed.
- [ ] Outstanding errors have an owner and a next action.
