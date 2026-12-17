![Florisoft logo](https://raw.githubusercontent.com/florisoft/User.Manuals/main/fslogo.png)

# Manual – Order Picking (Picking App)

## Introduction

**Generic picking** allows a warehouse employee to process work orders on a mobile device. The app guides the user through obtaining a work order, collecting and registering products, and completing the assignment.

The workflow is configured entirely through policies. Florisoft can therefore assign a work order automatically or let the employee select one. A pick can also be registered with a button, a verification scan, per colli or in partial quantities.

This manual describes the user workflow and explains within each step which policies determine its behaviour.

---

## Licence requirements and prerequisites

Order Picking requires:

- access to the Florisoft **Picking App**;
- access to the `Logistics.Picking.OrderPicking` use case;
- a valid employee;
- a scanner or camera for scanning workflows;
- available work orders and stocks;
- for printing: a configured printer and layout, and a reachable Job Agent;
- the corresponding licences for additional actions.

The `UseCaseKind` policy determines which picking use case starts. Select `GenericPicking` for the workflow described in this manual. The other available value is `PalletPicking`; `Unknown` does not start a usable Order Picking workflow. `GenericPicking` is the default when no different value is configured.

## Where can you find the policies?

Open the **constants screen** in the Backoffice and navigate through **System → Users → Policy Management** to **Apps → Logistics → Picking**. The subgroups **Packing List**, **Instruction Scan**, **Alternative Location** and **Order Picking** contain the settings for the corresponding process steps.

For more information about creating, assigning and prioritising policies, see the [Policy Management manual](https://github.com/florisoft/User.Manuals/blob/main/BASIS/Policy%20Management/Manual%20Policy%20Management%20EN.md).

> An empty policy value can fall back to an existing Backoffice setting or default behaviour. Test a changed configuration with a separate test policy and a representative work order first.

---

## The order picking process in brief

1. Open **Generic picking** and identify the employee.
2. Select one or more employee groups if required.
3. Accept the automatically assigned work order or select one manually.
4. Check the overview and activate the work order.
5. Go to the displayed location and scan the product or carrier.
6. Check the details and register the pick using the configured method.
7. Process an alternative location or discrepancy if required.
8. Repeat until all products have been processed.
9. Complete the work order.
10. Perform any additional actions and close the assignment.

---

## Step 1 – Start the app and employee context

Open the Florisoft Picking App and select **Generic picking**. If no employee is known yet, Florisoft first asks for identification. All scans, claims and picking activity are then linked to this employee.

Depending on the configuration, the user can select one or more employee groups. The selected groups are saved in the user state and reused in the next session. They determine which work orders Florisoft may offer.

The employee groups shown in the app are the **salesperson groups** from the Backoffice. Create or edit them in the constants screen under **Salesperson group**. Enter the group code and name there, and add the salespeople/employees who belong to the group. The app retrieves only the groups linked to the signed-in employee.

Two Backoffice policies determine which group is recorded when pick orders are entered or delivered:

- `Backoffice_Logistics_Pickorders_Entry_ShowUserGroup` shows the **Salesperson group** field in the pick-order entry screen;
- `Backoffice_Logistics_Pickorders_Entry_DefaultUserGroup` enters the configured salesperson group in that field by default. This default works only when `Backoffice_Logistics_Pickorders_Entry_ShowUserGroup` is enabled.

The selected group is stored on the work order. When the picker selects one or more groups in the app, only work orders assigned to one of those groups are loaded. When no group is selected, the app applies no group restriction. Use a default group to assign new work orders consistently to the correct team or department; the employee-to-group links then determine who can select that group in the app.

### Work orders per customer and location cluster

To divide picking assignments by warehouse area, link the required **Sales Group** to each location cluster under **Cluster** in the constants screen. Ensure that locations are linked to the correct cluster and employees to the relevant salesperson group.

Enable `Pickorders_Entry_ShowOrderingMethod` to display the delivery grouping choice. When using **Deliver via PDA**, select **1 order per debtor - cluster**. Florisoft groups the selected lines by customer and location cluster and copies the cluster's salesperson group to the new work order. Check the resulting work orders and their groups in the Order Picking app.

The app shows this generic workflow only when `UseCaseKind` is set to `GenericPicking`. Selecting `PalletPicking` starts a different use case to which this manual does not apply.

---

## Step 2 – Determine available work orders

Before the picker sees an assignment, Florisoft limits the available work by date, stock and availability.

The `OrderDateFrom` and `OrderDateTo` policies determine the permitted date range relative to the order date. If no policy value is entered, Florisoft can fall back to the existing pick-order date settings in the Backoffice.

Use `AvailableStocks` to select the stocks from which pick items may be loaded. An empty policy can use the existing list of pick-order stocks. Check this selection carefully: a work order may be absent when its stock is not allowed.

When `UseLogisticParcels` is enabled, Florisoft includes logistic parcels in the availability check. `RemoveLogisticParcelWhenZero` then determines whether such a logistic parcel is removed when its remaining quantity reaches zero. The latter can fall back to the existing system setting.

The policy setting `IniSettings_FSSystem_Pickorder_PakstatusMoetWordenGepakt` determines whether a pick order receives the **Must be picked** status. With the default value `true`, this status is also set during normal delivery and printing. As a result, work orders may be created for orders that should not be delivered via the PDA. Disable the setting when work orders should be created exclusively through **Deliver via PDA**.

The `Backoffice_Logistics_Pickorders_Entry_ShowOnlyForPDADelivery` Backoffice policy determines whether the **Deliver via PDA only** option is visible in the pick-order entry screen. Enable it only when planners must be able to explicitly record, while entering a pick order, that it is intended for delivery via the PDA. The policy exposes the option; it does not change pick orders that have already been entered.

By default, Florisoft first displays the entry screen when a planner opens a pick order. This lets the planner change the walking route and, when the option is available, the sales group. When a walking route is already set for a pick order, `Backoffice_Logistics_OrderPick_InputNotRequiredWhenSet_WalkingRoute` can skip this entry screen. Enable this Backoffice policy when planners want to retain the predefined route and continue directly to the picking flow. Without a walking route, the normal entry screen remains available.

`PickOrderSplitStrategy` determines how a required quantity is distributed over available unique carriers:

- `SmallestCarriersFirst` uses the smaller available carriers first and is the default behaviour;
- `FullCarriersFirstThenRemainder` uses full carriers first and processes the remainder afterwards.

This distribution affects which location and unique carrier are offered for a pick item.

---

## Step 3 – Obtain a work order

The `WorkOrderAssignmentStrategy` policy under **Apps → Logistics → Picking → Order Picking** determines how the picker receives a work order.

### Automatic assignment

With `Automatic`, Florisoft reserves a suitable assignment based on the employee groups. This is the default strategy.

The **Overview** screen shows information such as:

- the work order number;
- the carrier, if applicable;
- the total number of picks;
- the numbers of colli, boxes and stems;
- customer and order numbers;
- any order and picking instructions.

### Prepare for export

When **Prepare for export** is selected for a sales order with a corresponding **order header**, the Picking App shows a **Prepare for export** warning for that order. The picker sees this instruction in the work-order overview and for the related pick item.

> **Note:** Without a matching order header, this warning is not shown.

The warning is linked to the individual order. Therefore, select the checkbox when creating or changing the sales order; the checkbox on the customer is only a default for new orders and does not change existing orders.

Check the information and tap the **arrow** button to activate the work order. Changing the employee groups requests an assignment for the new selection. Use **Refresh** when that button is shown.

### Manual assignment

With `Manual`, the **Work orders** screen opens first. The user can filter the list by employee group and sees the work order number, total number of colli and remaining time until departure for each assignment.

1. Tap the required work order.
2. Tap **Confirm**.
3. Check the overview.
4. Tap the **arrow** button to activate the assignment.

`WorkOrderUrgencyThreshold` determines when the departure time is shown as urgent. The default threshold is 30 minutes. When the remaining time falls within that threshold, the assignment receives a prominent urgency marker.

The `Backoffice_Logistics_OrderPick_AuthorizeInvoiceHeaderUrgent` Backoffice policy enables the **Work order priority** button in the pick-orders screen. An authorised user can use it to change the priority marker on the `XORDERKOP`. The app displays this marker as an urgent work order and sorts priority assignments before non-priority assignments. `WorkOrderUrgencyThreshold` then determines whether the remaining departure time has passed the urgency threshold and therefore how prominently the urgency is displayed.

To inspect a work order and its progress, open **Work order priority** under **PDA Picking** in the pick-orders screen and select the work order. Its pick orders appear below, including the product description, quantities to pick and picked, and the **Completed** or **Not completed** status. The overview changes when you select another work order.

### Manual processing sequence

To assign automatic work orders in a manually defined order, set `AutomaticWorkOrderAssignmentOrder` to `Sequence`. The default value, `UrgencyAndDeparture`, retains the existing urgency and departure-time ordering.

With `Sequence` enabled, open **Work order priority** in Backoffice and sort the list by **Sequence**. Select one or more work orders and use the arrows to move them one position, to the top or to the bottom. Florisoft saves the changed sequence; during automatic assignment, the work order with the lowest sequence is prioritised.

The arrows can only be used while the list is sorted by **Sequence** and no search filter is active. Outside that situation, the arrows remain visible but cannot be used. In this ordering variant, **Sequence** and **Urgency** cannot be edited directly. Set the policy back to `UrgencyAndDeparture` to use the existing urgency and departure-time ordering again.

Use `Backoffice_Logistics_OrderPick_PriorityScreen_FilterOnlyDeliveredViaPDA` to limit the Backoffice priority screen to pick orders delivered via the PDA. When enabled, other pick orders are excluded from this overview. Use this filter when priorities on this screen are managed exclusively for the PDA picking flow; otherwise, a planner may expect an existing pick order to appear here.

Use these settings together for visibility and control: the Backoffice policy determines whether planners may manually mark an assignment as priority, while the Picking policy determines when its departure time requires extra attention.

### Temporary reservation

A claimed assignment remains reserved for the employee temporarily. If it is not activated in time, Florisoft releases the claim. The user receives a message and must retrieve a new assignment. This prevents abandoned work orders from remaining blocked.

### Sort distribution labels when printing

Set the print order of distribution labels through the `IniSettings_FSTeleverkoop_VerdeelstickerSortering` policy. Choose the required sort values, such as `LocatieCode`, `Barcode_chrono` or `stickerVan`. Use `LocatieCode` to sort the labels by location code.

---

## Step 4 – Activate the work order and print documents

After activation, the **Orderpicks** screen opens. The `ActivateWorkOrderAdditionalActions` policy determines which actions Florisoft performs immediately during activation. The supported actions are `PrintPackingList` and `PrintPickItemLabels`; an empty list performs no automatic action.

### Choose printers with a QR code

To send the packing list and pick-item labels to the required printers through a printer situation, enable `ActivateWorkOrderPrinterPrompt` under **Order Picking**. Create a policy situation linked to a policy profile that configures the printers and layouts for both documents. The picker can then choose the required printers when activating a work order.

After claiming a work order, the picker taps the **arrow** to activate it. The app first requests the printer situation QR code. Scan an FSQR code containing the situation name. A valid scan activates the situation and then activates the work order. The picker can also scan a situation that is already active. The configured print actions then use the printers from the policy profile.

If the picker cancels the scan or the QR code contains no printer situation, the work order is not activated and the existing claim remains available. A packing list can also be printed as a separate action at completion, as described in step 10.

### Automatically print pick-item labels

Select `PrintPickItemLabels` in `ActivateWorkOrderAdditionalActions` to automatically print labels for the work order's remaining pick items after its first claim from **Open**. Resuming an already claimed work order does not send another automatic print job. After releasing and claiming it again, the action runs again for the pick items that remain. Configure the following policies under **Order Picking → PickItemLabelPrintSettings** first:

- `PickItemLabelPrinter`: the printer for pick-item labels;
- `PickItemLabelLayout`: the layout for pick-item labels.

By default, Florisoft respects the customer's **PreventLabelPrinting** setting. If that setting is enabled for every customer in the work order, no pick-item-label job is sent and the work order still activates. Enable `PrintLabelsForAllCustomers` only when pick-item labels must always be printed, including for customers that prevent label printing.

After successful submission, Florisoft shows the usual message that the print job was sent to the configured printer. This message confirms that the job was submitted, not that the labels were physically printed. Always use a test work order when setting up or changing a printer. A separate message is not always available for an unknown or unreachable printer.

### Automatically print a packing list

For automatic printing, the policies under **Packing List** must be configured correctly:

- `PrinterName` contains the printer;
- `ReportName` contains the packing-list layout and is selected from the available packing-list layouts;
- `Enabled` enables or disables packing-list printing;
- `GroupPickItemsForPackingListType` determines how lines are grouped.

`Customer` groups lines by customer and is the default. `CustomerOrderName` groups them by customer and order name.

The Job Agent must be reachable to send the print job to the printer. Florisoft shows a message when a printer or layout is missing or printing fails. Check this message before starting the physical picking process.

We recommend using the [FSQR configuration for the packing list](../../../../BASIS/FSQR/Manual%20FSQR%20-%20EN.md#order-picking-packing-list) to choose which values Final Outbound Check can read from each order item’s QR code.

### Printing during Deliver via PDA

During **Deliver and print via PDA**, Florisoft normally prints the packing list and pick-order labels when the printer and layout settings are configured correctly. These Backoffice policies determine whether printing is allowed for each document type:

- `Backoffice_Logistics_OrderPick_AllowedToPrintPackingListToPDA`: disable it to prevent the packing list from printing in this PDA flow.
- `Backoffice_Logistics_OrderPick_AllowedToPrintStickersToPDA`: disable it to prevent the labels from printing in this PDA flow.

---

## Step 5 – Read the pick list

Each product line shows the information the picker needs to recognise the correct product and location. The default line includes the product image, description, location, customer, order number, quantity, parcel characteristics, parcel suffix, unique carrier and any instructions.

When a parcel word is available, the pick line shows it below the product description as an additional identifier. The product description remains visible. Use `StockItemWordReferenceKind` to configure how the parcel word is found.

The `LocationDisplayType` policy determines which location information is shown:

- `LocationCode` shows the location code and is the default;
- `LocationDescription` shows the location description.

### Pick-item order

The list of remaining pick items follows the configured print order of the distribution labels. This lets the picker use the labels in the same order as the items in the app. A linked walking route does not override this order.

The existing setting for skipping distribution-label sorting can disable sorting; in that case, the same order as the labels is not guaranteed.

`StockItemIdentifier` determines which parcel identifier is visible. Available values are `None` (default), `StockItemNr` and `VStockItemNr`.

`StockItemWordReferenceKind` determines how Florisoft finds the parcel word in the `WOORDEN` table. `ParcelID` uses the parcel number, `VParcelID` uses the V-parcel number and `Unknown` uses no defined reference method.

### View processed pick items

Use the **Processed** view to check the regular pick items that have already been registered during the active work order. Tap the switch above the list to change between the open and processed views. The processed view uses the same list layout as the open list and shows only completed items; the most recently registered item appears first.

A completed item remains visible in **Processed** even if its stock is exhausted or its logistic parcel has been removed. The shown location comes from the recorded pick or order line, so opening this view does not create a missing-stock exception.

You can continue scanning an open pick item while **Processed** is displayed. Florisoft then follows the normal picking flow; you do not first need to switch back. Open a completed regular pick item to review its details. Its completed pick registration cannot be changed from this screen.

When a discrepancy is registered, the processed item shows the actually completed quantity. An unresolved discrepancy is shown separately and is excluded from that completed quantity.

### Details screen contents and order

The ordered `PickItemDetails` list determines which additional fields appear on the details screen and their order. Available values are:

- `Sku`: parcel number or SKU;
- `Word`: parcel word;
- `S1`, `S2`, `S3`, `S4` and `S5`: sorting characteristics;
- `Color`: colour;
- `PackagingCode`: packaging code;
- `PackagingUnit`: packaging unit (VE) of the order line;
- `TotalColliToPick`: original total number of colli to pick;
- `Remark`: remark;
- `ArticleNumber`: article number.

An available `Remark` appears by default in **Orderpicks** and **Details** and can also be added as a detail item through `PickItemDetails`. In **Orderpicks**, the display is limited to two lines; an ellipsis indicates that the text is longer. Open the pick item to read the full remark in **Details**. The manual order-line remark (`OPMERKING`) takes precedence; if it is empty, the app displays the webshop note from **Stock > Note** (`OPMERKING2`). Remarks are not combined.

The default list contains `Sku`, `Word`, `S1` through `S5`, `Color` and `PackagingCode`.

An information marker indicates that a product may be divided over multiple locations or stock records. The progress indicator at the bottom shows how many lines have been processed. Pull the list down to retrieve the current work order again.

---

## Step 6 – Pick a product

1. Go to the location displayed for the product.
2. Check the product, characteristics, quantity and any instructions.
3. Scan the barcode of the stock parcel or unique carrier.
4. Check the **Details** screen.
5. Take the stated quantity.
6. Register the pick using the configured method.

The combination of three policies determines the confirmation method:

- when `SplitOrderPicking` is enabled, the picker enters the number of full colli and any remainder;
- `ScanPerUnitMode` determines how each colli is checked: `AllBarcodes` counts every scan, `PickItemBarcodes` accepts only a matching pick-item label and `UniquePickItemBarcodes` accepts such a label only once. The app shows a counter and automatically processes the pick item when the required number of colli has been scanned;
- choose `BarcodeQuantity` for `ScanPerUnitMode` to count the quantity represented by each scanned stock-item barcode. Configure the sales units for `ScanCode`, `ScanCode2` and `ScanCode3` under **Constants → System → Barcode sales unit** and make sure the corresponding stock-item contents are filled in. The opening scan from the overview also counts. A scan exceeding the remaining quantity is rejected; scan a smaller unit instead;
- use `PickedQuantityDisplayType` to display quantities and scan progress in `Stems` (pieces) or `Colli`. With a partial colli, the colli count can remain unchanged while pieces are added;
- `ConfirmPickWithScanMode` determines how the picker confirms the active product: `StockItemBarcode` requires a matching stock-item barcode and `OrderItemBarcode` a matching pick-item label. This setting is used only when `ScanPerUnitMode` is disabled;
- when all three are disabled, the picker confirms with the **check-mark** button.

`ScanPerUnitMode` and `ConfirmPickWithScanMode` are `Disabled` by default. `SplitOrderPicking` behaves as disabled when no value is configured.

Preferably configure one primary method. `ScanPerUnitMode` takes precedence over `ConfirmPickWithScanMode`; combine them only when the scan-per-colli flow has been deliberately tested. Always test a combination with `SplitOrderPicking` separately so that the screen instruction and the expected picker action remain clear.

After successful registration, Florisoft reduces the remaining quantity. A fully processed line disappears from the open pick list and is available in **Processed**. When `RemoveLogisticParcelWhenZero` is enabled, a used logistic parcel can also be removed at zero; the processed item remains available for review.

---

## Step 7 – Pick manually

The `AllowManualPicking` policy determines whether the user can continue without a working scan. It is disabled by default.

When manual picking is allowed:

1. swipe across the relevant product line;
2. tap the **hand icon**;
3. confirm that the product is being registered manually;
4. check the details screen;
5. confirm the pick.

When you confirm the pick, Florisoft marks the order item as manually picked. If the order item does not exist yet, Florisoft saves this information on the division and automatically transfers it to the order item during posting.

Use this option only when a barcode is missing or cannot be scanned. The picker remains responsible for checking the product, location and quantity.

---

## Step 8 – Use an alternative location

An alternative location is available when `UseLogisticParcels` under **Picking** is enabled. When this policy is disabled, the location action is hidden and pressing and holding does not open alternative locations. `AllowAlternativeLocationSelection` under **Alternative Location** determines whether the picker may select stock from another location. It is enabled by default. The action is meaningful only when the pick item has available logistic stock records. When `UseLogisticParcels` is enabled and no matching logistic parcel is available, Florisoft automatically processes the remaining quantity as a distribution check using the reason configured in `ExceptionReasonMissingInventory`.

1. Press and hold the product line, or swipe across it and tap the **location icon**.
2. View the available alternative locations.
3. Select a stock record. The app shows its location, unique carrier and available quantity.
4. Tap the **check mark**.
5. Confirm the selected location.
6. Check the details screen and register the pick.

Florisoft books the pick against the selected location and unique carrier. When `AllowAlternativeLocationSelection` is disabled, the user cannot confirm the alternative selection. When no allocatable logistic parcels are available, there is no alternative location to select and the remaining quantity is processed through the distribution-check flow described above.

---

## Step 9 – Process discrepancies

When insufficient stock is available, Florisoft can create a distribution check. `ExceptionReasonMissingInventory` determines which exception reason is used.

If the Exception Registration integration and licence are available, the picker can also register a discrepancy from a pick item. This is possible both from the to-process list and from **Processed** for an already completed pick item:

1. swipe across the product line;
2. tap the **exclamation mark**;
3. select a reason and enter the requested information;
4. confirm the discrepancy.

Florisoft then reloads the work order and adjusts the outstanding quantity. For a discrepancy on an already completed pick item, Florisoft also reduces the registered picked quantity and, when present, the contents of the linked carriers. The pick item remains visible in **Processed** with the corrected quantity.

### Discrepancy on a unique carrier

The policies under **Alternative Location → Carrier Discrepancy** determine whether a specific carrier can be reported as discrepant.

`AllowRegisterUniqueCarrierDiscrepancy` shows the discrepancy action on an alternative stock record when enabled. `UniqueCarrierDiscrepancyReasons` contains the permitted reason IDs from the selection list. Both settings are required for a usable workflow.

1. Swipe across the stock record.
2. Tap the **exclamation mark**.
3. Select a reason.
4. Confirm the registration.

Without valid reasons, Florisoft shows a message and returns the user.

---

## Step 10 – Complete the work order

When all lines have been processed, Florisoft indicates that the work order can be completed.

The `FinalizationMethod` policy under **Order Picking → Finalize Work Order** describes two variants:

- `Scan`: the user scans the configured completion barcode; this is the default;
- `Manual`: the user completes the finished work order with a button.

Florisoft always checks that the work order contains pick items, is complete and is still assigned to the active picker. An incorrect completion barcode is rejected, and an assignment with outstanding lines cannot be completed normally.

### Complete with a special instruction scan

The special instruction scan is part of completing the work order. Once all pick lines have been processed, the user scans the configured instruction barcode. Florisoft compares this scan with the barcode configured under **Instruction Scan**. If the barcode does not match, the work order remains open and Florisoft reports that the barcode is invalid.

After a valid scan, Florisoft first completes the work order. Only if completion succeeds does Florisoft perform the associated instruction. The configuration can be set to:

- print a packing list;
- print a production receipt;
- print either a packing list or a production receipt, depending on the type of work order;
- perform no additional print action.

Configure the instruction barcode, the required action, and the necessary printer and layout in advance. This printing action at completion is separate from automatic printing when a work order is activated, as described in step 4.

### Print address labels automatically

To provide address labels for completed work orders, you can automatically print one address label per customer after completion. The app does not open the address-label screen. A customer with multiple picking lines still receives one label.

Enable `PrintAddressLabels` under **Apps → Logistics → Picking → OrderPicking → FinalizeWorkOrder**. Printing requires the Address Label licence and a configured printer and layout under **Apps → Logistics → Shipping → AddressLabels → PrinterSetting**. See the [Address Label manual](../../App%20Shipping/Adress%20Label/Manual%20Address%20Label%20-%20EN.md) for printer configuration.

If the employee needs to select a printer for the address labels, also enable `AddressLabelPrinterPrompt`. After completion, the app asks for the printer situation's QR code; after a valid scan, the labels are sent to that printer. Without this setting, the app uses the configured address-label printer. If the scan is cancelled or printing fails, the work order remains completed. Check the printout before trying again.

### Select the packing-list printer through a policy situation

To use a different packing-list printer for each work situation, enable `WorkOrderPrinterPrompt` under **Order Picking → Finalize Work Order**. This policy is disabled by default.

When the work order is completed, the app first asks the user to scan the QR or barcode of a policy situation. Configure the required packing-list printer in that situation. After a valid scan, Florisoft activates the situation, completes the work order and sends the packing list to that situation's printer.

> `Manual` is specified in the Order Picking use case, but the currently reviewed app code still completes the work order through a completion scan. Use this policy value only when the manual variant is available in the app version being used.

After successful completion, Florisoft shows a summary. Each order group shows the quantities actually picked. Products for which an exception has been registered appear only below the totals of their own order group; other products are not shown there as exceptions. The exception quantity is not included in the picked quantity.

Tap the **check mark** to close the assignment and start a new work order.

---

## Step 11 – Perform additional actions

The `Addons_EnableAddons` policy under **Order Picking → Add-ons** determines which additional actions are offered after completion. Order Picking supports:

- `AdressLabel`: print an address label;
- `Returnables`: register outbound returnable packaging;
- `Photos`: add pictures to the work order.

A selected action is usable only when the corresponding licence and integration are also available. The general add-on values `CMR` and `ExceptionRegistration` are not offered through this Order Picking list.

Tap an additional action to open it immediately; there is no separate **Confirm** button.

### Print an address label

1. Open **Additional actions**.
2. Select **Print address label**.
3. Follow the steps to print the label.

### Register returnable packaging

1. Open **Additional actions**.
2. Select **Register returnables**.
3. Verify that Returnables Outbound shows the correct customer and order. The app resumes your active session for the same customer and order, or creates one new session and batch when none exists.
4. Register the outbound packaging.
5. Choose **Done** to process the count immediately according to the Returnables policies, close the session and return to Order Picking.

To leave without processing the count, choose **Cancel**. Choosing **No** keeps the count open. Confirming cancellation removes the entered batch items, stops the session and returns to Order Picking without administratively processing the quantities.

### Take and retain pictures

Follow the shared [manual for capturing and managing photos](../../Additional%20actions/Photos/Manual%20capturing%20and%20managing%20photos%20-%20EN.md). The photos are linked to the active work order. Then return to the summary and tap the **check mark** to leave the work order.

---

## Messages and solutions

### No work orders are available

- Check the employee groups.
- Check that the correct salesperson group is stored on the work order and that the employee is linked to that group.
- Check `Backoffice_Logistics_Pickorders_Entry_ShowUserGroup`, `Backoffice_Logistics_Pickorders_Entry_DefaultUserGroup` and `IniSettings_FSSystem_Pickorder_PakstatusMoetWordenGepakt`.
- Check `OrderDateFrom`, `OrderDateTo` and `AvailableStocks`.
- Check whether `UseLogisticParcels` matches the stock workflow.
- Tap **Refresh** and ask the planner whether assignments are available.

### The reservation has expired

The work order was not activated in time and has been released. Retrieve a new assignment and activate it within the available claim period.

### The barcode is not recognised

- Check that you are scanning the correct stock parcel or carrier.
- Check that the product belongs to the active work order.
- Check the location and configured confirmation method.
- Use manual picking or an alternative location only when allowed.

### There is insufficient stock

Check the location and unique carrier. Select an alternative location or register a discrepancy if available. Also check that `ExceptionReasonMissingInventory` is configured correctly.

### Printing does not work

Check whether automatic printing at activation is enabled and the correct action is selected. For pick-item labels, check `PrintPickItemLabels`, `PickItemLabelPrinter`, `PickItemLabelLayout` and that the Job Agent is reachable. If labels are incorrectly printed again, or are not printed again, during **Deliver via PDA**, check `Backoffice_Logistics_OrderPick_AllowedToPrintStickersToPDA`. The message that a job was sent to a printer confirms only submission; always check the physical result when setting up or changing a printer. For a packing list, check the printer and layout, whether printing from the PDA is permitted, and the selected packing-list grouping. For printing after the completion scan, also check the configured instruction barcode and its associated print action. When scanning a printer policy is required, also check `WorkOrderPrinterPrompt` and the QR or barcode for the policy situation.

### An additional action is unavailable

Check the corresponding licence and the required integration. For photos, also check the policies, storage location, and access permissions described in the [manual for capturing and managing photos](../../Additional%20actions/Photos/Manual%20capturing%20and%20managing%20photos%20-%20EN.md).

---

## Important for a correct configuration

- Use `GenericPicking` as the `UseCaseKind` for this workflow.
- Select one clear picking method and do not combine `SplitOrderPicking`, `ScanPerUnitMode` and `ConfirmPickWithScanMode` without deliberate testing.
- Test the available stocks, carrier distribution and location display with actual warehouse data.
- Test every printer, layout and instruction barcode before using the policy in production.
- Record shortages as discrepancies, not as fully picked.
- Test the completion method and all add-ons with the same permissions and licences as the end user.
