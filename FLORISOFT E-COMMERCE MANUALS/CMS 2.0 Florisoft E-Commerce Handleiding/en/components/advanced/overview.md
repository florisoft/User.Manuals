# Overview

[Advanced](README.md) · [Nederlands](../../../nl/components/advanced/overview.md) · [Deutsch](../../../de/components/advanced/overview.md) · [Français](../../../fr/components/advanced/overview.md) · [Español](../../../es/components/advanced/overview.md)

Use **Overview** to display the child pages of one or more CMS pages as cards. For example, create an inspiration page with a card for each topic.

## Add Overview

Open the page in the CMS editor. In **Navigator**, click the add-component button next to the page or group. Select **Overview** under **Advanced**.

![The Overview tile has a four-square icon and an add button in the lower right.](../../../assets/screenshots/components/overview/picker.nl.jpg)

## Choose which cards to show

Create the card template before linking it. Add a **Layout**, place a **Header** inside it, and open the tab with the gear icon for each component. Under **Tag**, assign **Link** to the Layout and **Title** to the Header. Save the template. Each card then uses the title and link from its child page.

1. In **Pages**, create the child pages. Use the add-subpage button next to the page they belong under.
2. Start on **Desktop**. Select **Overview** and choose one or more parent pages whose child pages you want to show.
3. Under **TemplateId**, choose the card template, then set the maximum number of items, items per row, pagination, and gap.
4. Switch to **Tablet** and **Mobile** to adjust those settings for each screen size. The selection of parent pages applies to all devices.
5. Enable pagination if visitors should be able to browse more pages of cards. For the gap between cards, choose a preset or enter a custom value.
6. Check the layout and content of the cards in the CMS preview on desktop and mobile. In edit mode, you cannot open the child pages from the cards.
7. Once the overview page and its child pages are published, open the overview in the storefront. Click each card to check that it opens the correct child page.

The page containing **Overview** is excluded from its own list of cards.

![The Dutch Overview settings on Desktop show the parent page, card template, items per row, pagination and spacing.](../../../assets/screenshots/components/overview/settings-responsive.nl.jpg)

![Two Overview cards side by side, titled Planten voor schaduw and Planten voor zon.](../../../assets/screenshots/components/overview/cards-preview.nl.jpg)

The card template gets each card’s title from the corresponding child page settings.

[Create and manage a page](../../pages/manage-pages.md) · [Make a card image clickable](../../editor/page-tags.md#make-a-card-image-clickable)

## Skip child pages

Select **Overview** and open the gear tab. Under **PageOffset**, enter how many child pages to skip at the start. Enter **1** to start with the second child page or **0** to start with the first. The offset applies before pagination. Check which card appears first in the CMS preview.

![The PageOffset field on the gear tab.](../../../assets/screenshots/components/overview/page-offset.nl.jpg)
