<img src="../../fslogo.png" alt="Florisoft-logo">

# Florisoft Manual Order List Connection Server

The order list connection allows you, as a supplier, to offer an assortment to a buyer and receive their orders. This manual covers setup and daily use on the **server side**. It describes the **Florisoft webservice between two Florisoft systems**; Floriday and other connection types use different settings.

For the other side of the connection, use the [client manual](../Client%20Order%20List%20Component/Manual%20Order%20List%20Connection%20Client%20-%20EN.md).

## Table of contents

[Preparation](#preparation)<br>
[Giving a debtor access](#giving-a-debtor-access)<br>
[Making an order list available](#making-an-order-list-available)<br>
[Settings for assortment and orders](#settings-for-assortment-and-orders)<br>
[Linking end customers](#linking-end-customers)<br>
[Checking a test order](#checking-a-test-order)<br>
[Daily use](#daily-use)<br>
[Troubleshooting](#troubleshooting)<br>
[Daily checklist](#daily-checklist)

## Preparation

As the supplier, you make an assortment available and receive orders from the buyer. Retrieval and sending are started on the client side.

Ask your administrator to check the order list server license and a working Florisoft webservice. Agree with the buyer on lists, ordering days, units, prices and end-customer codes. Screen labels may differ between versions. The Dutch setting names below identify the corresponding controls in the Dutch interface.

## Giving a debtor access

|Step|Explanation|
|:--|:--|
|**1**|Open **Constants → Organs → Debtor data → Debtors** and open the buyer’s debtor. Create it if necessary.|
|**2**|Open **Internet → Internet access**. Check **Deze klant heeft toegang via het Internet** and enable **Deze klant mag ophalen via de webservice koppelingen**.|
|**3**|Set **Password voor klant**. Agree on the **Userid**. This is usually the debtor number; a separate login name only works when the server is configured to support it.|
|**4**|Check that the debtor is not blocked for delivery and save the changes.|
|**5**|Provide the exact webservice URL, Userid and password to the buyer through the agreed channel. Ask the buyer to run **Test Inloggen**.|

## Making an order list available

|Step|Explanation|
|:--|:--|
|**1**|Open **Constants → Locations → Order lists → Order lists** and open the list to offer. For a new list, enter a recognizable **List code** and **Description**.|
|**2**|Check the day of the week and the assortment. Match the day to the buyer’s local list.|
|**3**|Open **Internet access** and check **Deze bestellijst staat open op de webshop** and the opening hours.|
|**4**|Open **Accessible debtors** and grant access to the buyer’s debtor.|
|**5**|Check the S checkbox, description, characteristics, prices, sales unit, pieces per package and minimum quantity on the order list parcels. Save the changes.|

The S checkbox controls webshop visibility. The assortment offered through the connection also depends on the debtor settings.

## Settings for assortment and orders

Open **Internet → Webservice Bestellijst** on the debtor. Configure only the options required for the agreed workflow.

|Setting|Purpose|
|:--|:--|
|**Alle bestelpartijen sturen, ongeacht de S vink**|Use this to offer parcels even when their S checkbox is cleared.|
|**Artikelgroepen en productgroepen sturen**|Use this if the buyer needs article and product group information.|
|**Bestelpartijen ophalen via Webshopcache**|Match this choice to the server configuration.|
|**Bestellingen interne Verkoopeenheid versturen**|Agree on internal or external sales units and check the result using a test parcel.|
|**Kale prijs meesturen van bestelpartijen**|Agree on the price information the buyer needs and check their price calculation.|
|**Meegestuurde prijs overnemen**|Use this if the received order should determine the price. Check it together with the price sent by the client.|
|**Mag bestellingen plaatsen op inactieve bestelpartijen**|Ask the administrator whether this fits your workflow; do not enable it simply to bypass a rejection.|

Agree separately on the order date and any date conversions. A date entered on the client may be different after conversion on the server.

## Linking end customers

Agree whether the buyer sends aggregated orders or passes the end customer with each order.

|Workflow|Configuration|
|:--|:--|
|Identical debtor numbers|Use **Ontvangen eindklant direct koppelen aan interne debiteur** when the received code is your internal debtor number.|
|Different debtor numbers|Disable direct linking and define the mapping through **Debiteur externe debiteur instellingen**.|

Ask the buyer to enable **Bestellijst de echte klantcode meesturen** and disable **Klantcode in opmerking meesturen** when the code must be linked to a debtor. If needed, have a different external customer code configured for each end customer. Test the mapping with one known end customer before expanding it.

## Checking a test order

Agree on a test order: it will be created or updated in your system.

|Step|Explanation|
|:--|:--|
|**1**|Ask the buyer to retrieve the assortment manually and check the selected external list together.|
|**2**|Ask the buyer to place one small order and send it using **Internet → [supplier] → Bestellingen versturen** on the client side.|
|**3**|Check the received order: order list, debtor, end customer if applicable, order date, quantity, unit and price.|
|**4**|For example, for 2 packages containing 20 pieces each, verify that 2 packages / 40 pieces are processed using the agreed price basis.|
|**5**|Test the change and, if applicable, cancellation procedure together. Do not assume deleting an order locally on the buyer’s side automatically cancels it.|
|**6**|Ask the buyer to enable automatic processing only after retrieval, sending and receipt have been checked.|

## Daily use

|Step|Explanation|
|:--|:--|
|**1**|Before the ordering period, check that the correct lists and parcels are available. Maintain prices, units, minimum quantities and opening hours.|
|**2**|Check received orders for customer, date, quantity and price. If anything differs, ask the buyer to review the sending result for each order.|
|**3**|Communicate changes, discontinued assortment and exceptions promptly. Updating the client may change, deactivate or, depending on settings, delete parcels.|
|**4**|If the sending outcome is uncertain, check whether the order has already been received before the buyer sends it again.|
|**5**|At the end of the day, check that expected orders have been received and assign outstanding errors to a responsible person.|

**Please note:** an updated **Zend Tijd** on the client does not prove that all orders were accepted. It may also be updated after processing that produced individual order errors. The client timer performs retrieval and/or sending; you do not need to configure a client timer as a server user.

## Troubleshooting

|Problem|Check and next action|
|:--|:--|
|Buyer cannot log in|Check URL, Userid, password, webservice access, delivery block and webservice availability.|
|Buyer cannot see an order list|Check accessible lists, opening hours and the agreed weekday. Ask the buyer to check their weekday filter as well.|
|Articles are missing|Check the S checkbox and **Alle bestelpartijen sturen, ongeacht de S vink**. Ask the buyer to check selection and photo filters.|
|Order is booked to the wrong debtor|Check the received end-customer code and direct linking or external debtor mapping.|
|Quantity, price or date differs|Compare units, pricing agreements and date conversions on both sides. Check whether the client has already allocated quantities using Ctrl-B.|
|Some orders are rejected|Compare each order error with the parcel and receiving conditions. Some orders may already have been received.|
|Buyer experiences a timeout|Check received orders first, then the connection. Agree on what still needs to be sent.|

When contacting support, provide the list code, time, affected parcel, selected date and error message. Do not share passwords.

## Daily checklist

- [ ] Assortment, prices and units are up to date.
- [ ] The buyer has access to the intended list.
- [ ] Expected orders have been received and checked.
- [ ] Changes and uncertain outcomes have been agreed.
- [ ] Outstanding errors have an owner and a next action.
