# Level 3 · Find plants for your space

[Quickstart](README.md) · [Nederlands](../../nl/quickstart/level-3.md) · [Deutsch](../../de/quickstart/level-3.md) · [Français](../../fr/quickstart/level-3.md) · [Español](../../es/quickstart/level-3.md)

Build a catalogue homepage with two ways into the range and a grid of featured products. The left section has an introduction and a button for plants that thrive in sun. The right section has a photo and a button for shade plants. On mobile, the sections stack. The product grid appears below them on every screen. Have a photo, the addresses of two existing category pages, and an existing offer with products ready. Adjust the example copy to suit your range.

## 1. Create the page

1. Under **Content management (CMS)**, open **Pages** and click **+** above the page list.
2. Enter *Find plants for your space* under **Page Title** and check **Url**. Leave the template field empty and keep **Is visible in navigation** unchecked for this practice page.
3. Click **Submit**. Open the new page with the arrow button in its row. [Create a new page](../pages/manage-pages.md#create-a-new-page)

## 2. Build the structure in Navigator

1. Click the add-component button beside the page name. Search for **Header**, click **+** on its tile, and select the component. Enter **Find plants for your space** and choose **H1** under **Heading level**.
2. Use the add-component button beside the page name to add a **Layout** below the Header. Use the add-component button beside this Layout to add two Layouts inside it. Both nested Layouts should have the same indentation.
3. Add the components from the table using the add-component button beside the relevant nested Layout. Check their order in **Navigator**. [Layout](../components/basic/layout.md#build-a-section-with-nested-layouts)

| Position in Navigator | Component | What to enter |
| --- | --- | --- |
| First nested Layout | **Paragraph** | *How much sun does your garden or balcony get? Choose plants for a sunny spot or explore varieties that grow well in shade.* |
| First nested Layout, below the text | **Button** | **Browse plants for sun**, linked to your category page for sun-loving plants. |
| Second nested Layout | **Image** | Use **Change image** to choose a photo of plants in a shady spot. [Image](../components/media/image.md) |
| Second nested Layout, below the photo | **Button** | **Browse plants for shade**, linked to your category page for shade plants. |

**Tip:** give the two nested Layouts descriptive names, such as *Plants for sun* and *Plants for shade*. Use **Identification name** on the tab with the gear icon. This makes it easier to select the right block when setting its width.

## 3. Set the layout for each screen size

1. Choose **Desktop** at the top of the editor and select the outer Layout. Open **Layout**, set **Layout type** to **Flexbox**, and choose the row direction under **Flex direction**.
2. Select the first nested Layout, open **Layout**, and set **Column width** to **8**. Set the second nested Layout to **4**. To change the width of the whole section, select the outer Layout and use **Size**.
3. Set both nested Layouts to **Flexbox** and choose the column direction so each button sits below its text or photo. Check in the desktop preview that the text section has more space than the photo section.
4. Choose **Mobile**, select the outer Layout again, and choose the column direction under **Flex direction** using the down arrow. Check that the text section appears above the photo section. Check that both sections also have enough room on **Tablet**. [Use a different layout on mobile](../components/basic/layout.md#use-a-different-layout-on-mobile)



To make a button fill the available width on mobile, select **Button** on **Mobile** and turn on **FullWidth**. Check both buttons in the mobile preview.

To clear a Mobile setting, use the reset button next to it. Mobile then follows Tablet if you set a value there, or Desktop otherwise.

If the two blocks are too close together on **Mobile**, select the outer Layout, open **Layout**, and adjust the gap between items. Check the spacing in the mobile CMS preview.

![The Dutch gap setting shows Off, S, M, L and Custom.](../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

## 4. Feature products with ProductsDisplay

1. In **Navigator**, click the add-component button beside the page name. Add **ProductsDisplay** below the outer Layout at the same level.
2. Select **ProductsDisplay**. In the page preview, click the offer button. In the Dutch preview, it is labeled **Aanbod**.
3. Choose the offer you want to feature and click **Save offer to products display**. Check **QueryParams** to see whether it shows the filters for your offer. [Choose and save an offer](../components/get-started/products-display.md#choose-and-save-an-offer)
4. Give the section the title **Featured plants**. Set **AantalPartijen** to **3** and choose **Grid** under **Layout**. Keep **Size** at its default. A lot is a group of products in the shop’s range.

![The Aanbod button opens the offer picker in the Dutch page preview.](../../assets/screenshots/components/products-display/offer-picker.nl.jpg)

## 5. Preview and save

1. Click both buttons in the page preview and check that each opens the correct category.
2. Check on **Desktop** and **Mobile** that the selected products appear below the two sections and that the cards are readable.
3. Click **Save**, shown as a floppy disk. Your catalogue homepage is saved as a draft in the CMS. [Save and publish](../pages/save-publish.md)
