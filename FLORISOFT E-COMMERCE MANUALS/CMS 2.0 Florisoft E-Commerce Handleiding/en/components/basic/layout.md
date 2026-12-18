# Layout

[Basic](README.md) · [Nederlands](../../../nl/components/basic/layout.md) · [Deutsch](../../../de/components/basic/layout.md) · [Français](../../../fr/components/basic/layout.md) · [Español](../../../es/components/basic/layout.md)

**Layout** is the building block you use to structure a page. Use it to group components, such as an image beside text, or give an entire section a shared background. You can also place several Layouts inside another Layout. Each block can then have its own content, width, and arrangement.

**Tip: want to set up a page quickly?** Choose components from [Get Started](../get-started/README.md) and add them directly under the page in Navigator. Use **Header**, **Paragraph**, and **StockTiles** to build a simple homepage without a Layout. [Follow the level 1 quickstart](../../quickstart/level-1.md).

## Where to find this component

Open the page in the CMS editor. In **Navigator** on the right, click the add-component button beside the page or group. Search for **Layout**. See [Add and arrange components](../../editor/manage-components.md) if you need help finding the controls.

![Layout component tile with its icon in the center and the add button in the lower right.](../../../assets/screenshots/components/layout/picker.en.jpg)

The **Layout** tile in the component picker. Click **+** in the lower right to add the component.

## Build a section with nested Layouts

1. Add **Layout** to the page for the entire section. This is the outer Layout.
2. Click the add-component button beside that Layout in **Navigator**. Add another **Layout** inside it.
3. Add a second nested Layout beside the first in the same way. Check that both are indented one level under the outer Layout.
4. Click the add-component button beside the first nested Layout and add [Paragraph](../get-started/paragraph.md) for a short explanation.
5. Add [Image](../media/image.md) to the second nested Layout and choose an image. Use [Header](../get-started/header.md) if you also want a heading above the explanation.

![The outer Layout contains two nested Layouts. The first contains Paragraph and the second contains Image.](../../../assets/screenshots/components/layout/nested-layouts.en.jpg)

Use the **outer Layout** to set how the nested Layouts are arranged together. Select a **nested Layout** to set its width or arrange the content inside it.

**Tip: give your Layouts descriptive names.** Choose **Desktop** at the top, select the Layout, and open the tab with the gear icon. Enter a name such as *Introduction* or *Collection photo* under **Identification name**. The name appears beside the component in **Navigator**, making it easier to find the right nested Layout.

## Choose between Flexbox and Grid

Select the outer Layout in **Navigator** and open **Layout** in its settings. Under **Layout type**, use the columns icon for **Flexbox** or the grid icon for **Grid**.

| Layout type | When to use it |
| --- | --- |
| **Flexbox** | For items arranged in a row or column. For example, place a block of text beside an image, or stack a heading, text, and a button. |
| **Grid** | For blocks arranged across rows and columns. For example, align a set of category cards in a regular pattern. |

![Under Layout type, Flexbox is selected using the left icon.](../../../assets/screenshots/components/layout/flex-type.en.jpg)

![Under Layout type, Grid is selected using the right icon.](../../../assets/screenshots/components/layout/grid-type.en.jpg)

Use **Distribution** to position items within the available space and **Alignment** to line up their edges or centers.

Choose **Desktop**, **Tablet**, or **Mobile** at the top of the editor. Open **Layout** and set the gap between items for that screen size. Select **Off**, **S**, **M**, **L**, or **Custom**. For **Custom**, enter a value such as `16px`. Expand the field to set row and column gaps separately. Check the result in the CMS preview.

![The Dutch gap setting shows Off, S, M, L and Custom.](../../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

With **Flexbox**, use **Flex direction** to place items next to one another or stack them. Use **Wrap** to set whether items can move to a new line when space is limited. With **Grid**, set the alignment and gaps for the grid. Flex direction and Wrap belong to Flexbox.

## Divide the width between nested Layouts

1. Select the first nested Layout in **Navigator**.
2. Open **Layout** and use the **Column width** slider from **1** to **12** for the selected screen size.
3. Select the next nested Layout and set its own value. Use equal values for blocks that should share the space evenly. Give a block a higher value when it should use more of the same row.
4. Check the proportions in the preview. The gaps between blocks and the available screen size affect how much room each block gets.

The screenshots show **Kolombreedte**, the Dutch label for **Column width**.

![The first nested Layout has a Flexbox column width of 8.](../../../assets/screenshots/components/layout/column-width-flex.nl.jpg)

For this example, use a **Flexbox** row. Set the nested Layout with **Paragraph** to **8** and the one with **Image** to **4**. This gives the explanation more room than the image. For three equal cards in **Grid**, use columns **1–4**, **5–8**, and **9–12**.

### Position an item in Grid

Select a nested Layout whose outer Layout uses **Grid**. Open **Layout** and select the start column and then the end column in **Column width**. For example, select columns **3** through **10** to center an eight-column block. Switch to **Tablet** or **Mobile** at the top to set a different position. Check the result in the CMS preview.

![Columns 3 to 10 are selected in the Dutch column-width settings.](../../../assets/screenshots/components/layout/grid-column-range.nl.jpg)

For an outer Layout directly under the page, choose **S**, **M**, or **L** under **Size** in its settings. Layout also offers **Off**. Select a nested Layout and use **Column width** under **Layout** to divide the space within the section.

![The Dutch Size setting for the outer Layout shows Off, S, M and L, with Off selected.](../../../assets/screenshots/components/layout/direct-size.nl.jpg)

## Use a different layout on mobile

1. Choose **Desktop** at the top of the editor and select the outer Layout.
2. Open **Layout** and, for example, choose **Flexbox** with the row direction to show two blocks side by side.
3. Choose **Mobile** at the top of the editor and reopen **Layout** for the same component.
4. Under **Flex direction**, choose the column direction using the down arrow. The blocks stack on mobile.
5. Check **Tablet** as well. At each screen size, review the order, text width, and gaps. Adjust the column width for the selected size as needed.

![In the mobile settings, the down arrow under Flex direction is selected for the column direction.](../../../assets/screenshots/components/layout/mobile-direction.en.jpg)

If you set a value on **Tablet** or **Mobile**, use the reset button next to it to inherit the value again. **Tablet** inherits from **Desktop**. **Mobile** inherits from **Tablet** when Tablet has its own value, and otherwise from **Desktop**. This also applies to settings such as padding and margin.

See also [Screen sizes and visibility](../../editor/device-visibility.md) and [Style a component](../../editor/component-styling.md).

**Tip: use a Layout as a spacer.** In a Flexbox row, add an empty nested Layout between two nested Layouts with content. Under **Column width**, give the spacer **2** of the **12** units, for example, and give the other blocks **5** each. For vertical space, use **Padding** inside a component or **Margin** outside it in the tab with the palette icon. Check in the CMS preview whether the empty column still makes sense on mobile.

**Tip: let visitors swipe through columns on mobile.** Put your Layouts in a **Slider** and use one block per slide. Set it to show **3** slides on Desktop and **1** on Mobile, for example. The blocks sit side by side on desktop and visitors can swipe to the next block on mobile. [Put Layouts in a Slider](../navigation/slider.md#put-layouts-in-a-slider)

## Set a link for each language

1. Select **Layout** in **Navigator** and open **Link** in the settings.
2. Choose the language under **Edit translations**.
3. Enter the destination under **Link address** in that language’s column. Repeat for each language that needs a different destination.
4. Open the page preview in each language and click the block to check the destination.

![The translation screen shows different link addresses for Dutch and German.](../../../assets/screenshots/components/layout/translated-link.en.jpg)

## Add a color overlay to the background

1. Select the Layout and open the styling tab with the palette icon.
2. Under **Background**, open **Overlay properties** and choose an **Overlay color**.
3. Set **Overlay opacity**. At **0%** the overlay is transparent. At **100%** it is fully opaque. Try **45%** and check that text over the image remains readable.

![The Overlay opacity slider is set to 45 percent.](../../../assets/screenshots/components/layout/overlay-opacity.en.jpg)

## Set a background video

1. Open **Media** in the **Layout** settings.
2. Use **Change media** to select a video file from the media library, or enter a **Video URL** if you are using a video link.
3. If needed, select a **Poster image** when that setting is available.
4. Open the page preview and check that the video appears and the block content remains readable.

![The Dutch Layout Media settings show the change media button, the position picker, and the Video URL field.](../../../assets/screenshots/components/layout/background-video.nl.jpg)

## Position a background image

Select the **Layout** and open **Media** on the sliders tab. Choose an image using the change media button. In the position picker, click or drag the marker to the desired spot, or enter **X %** and **Y %**. Check which part of the image remains visible in the CMS preview.

![The marker in the position picker is to the right of center.](../../../assets/screenshots/components/layout/background-position.nl.jpg)
