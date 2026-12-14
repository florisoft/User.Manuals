# Link page content with tags

[Overview](README.md) · [Nederlands](../../nl/editor/page-tags.md) · [Deutsch](../../de/editor/page-tags.md) · [Français](../../fr/editor/page-tags.md) · [Español](../../es/editor/page-tags.md)

Use **Tag** to fill a component setting with a value from the page settings. A heading can use the page title, for example, or a Layout can use both the page image and the page link.

1. Enter the values you want to use in the page settings.
2. Select the component in **Navigator**. Open the tab with the gear icon and look for **Tag**.
3. Select the tags available for that component. For **Header**, choose **Title**, for example. For a Layout, you can select **Image** and **Link** together.
4. Check that the page preview uses the intended text, image, or link. Check the resulting page in any other languages where it is available.

## Show the page title in a Header

1. Add a [Header](../components/get-started/header.md) to the page and select it in **Navigator**.
2. Open the tab with the gear icon and choose **Title** under **Tag**.
3. Preview the page. A page titled *Spring collection* displays **Spring collection** as the heading. Leave the Header text field empty when you want to use the page title.

![In the Header settings, Title is selected under Tag.](../../assets/screenshots/components/header/tag-title.en.jpg)

### Show the parent page title

Select **Header**, **Text Editor**, or **Paragraph**. Open the gear tab and select the parent page title under **Tag**. Preview a child page in the CMS to check that the title of its parent appears. In an Overview card, you can use this to show the section name alongside the child page title.

## Make a card image clickable

1. Open the child page settings. Set its image and check its web address.
2. Under **Templates**, open the card template selected in [Overview](../components/advanced/overview.md). Select the **Layout** you want to make clickable.
3. Under **Tag**, assign both **Image** and **Link** to that Layout.
4. In the CMS preview, check that the card shows the image from the correct child page. In edit mode, you cannot follow the card link.
5. Once the overview page and its child pages are published, open the overview in the storefront. Click the card to check its destination.
