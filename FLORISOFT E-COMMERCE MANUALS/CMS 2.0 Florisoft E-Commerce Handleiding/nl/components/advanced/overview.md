# Overview

[Geavanceerd](README.md) · [English](../../../en/components/advanced/overview.md) · [Deutsch](../../../de/components/advanced/overview.md) · [Français](../../../fr/components/advanced/overview.md) · [Español](../../../es/components/advanced/overview.md)

Gebruik **Overview** om subpagina’s van één of meer CMS-pagina’s als kaarten te tonen. Maak bijvoorbeeld een inspiratiepagina met een kaart per onderwerp.

## Overview toevoegen

Open de pagina in de CMS-editor. Klik in de **Navigator** op **Component toevoegen** naast de pagina of groep. Kies **Overview** onder **Geavanceerd**.

![De Overview-tegel heeft vier vierkantjes als pictogram en een plusknop rechtsonder.](../../../assets/screenshots/components/overview/picker.nl.jpg)

## Instellen welke kaarten verschijnen

Maak de kaart-Template vóór je die koppelt. Voeg een **Layout** toe, plaats daarin een **Header** en open bij elk onderdeel het tabblad met het tandwielpictogram. Zet bij **Tag** de Layout op **Link** en de Header op **Title**. Sla de Template op. Zo krijgt iedere kaart de titel en link van de bijbehorende subpagina.

1. Maak in **Pagina’s** de onderliggende pagina’s aan. Gebruik de plusknop **Subpagina toevoegen** bij de pagina waaronder ze horen.
2. Begin op **Desktop**. Selecteer **Overview** en kies bij **Bovenliggende pagina** één of meer pagina’s waarvan je de subpagina’s wilt tonen.
3. Kies bij **TemplateId** de Template voor de kaarten. Stel daarna **Hoeveelheid items**, **Items per rij**, **Paginatie** en **Ruimte tussen onderdelen** in.
4. Ga naar **Tablet** en **Mobile** om die instellingen per schermformaat aan te passen. Je keuze van bovenliggende pagina’s geldt voor alle apparaten.
5. Zet **Paginatie** aan als bezoekers door meerdere pagina’s met kaarten moeten kunnen bladeren. Kies voor de ruimte tussen de kaarten een vaste maat of vul zelf een afstand in bij **Aangepast**.
6. Controleer de indeling en inhoud van de kaarten in de CMS-preview op desktop en mobiel. In de bewerkmodus kun je de subpagina’s niet openen via de kaarten.
7. Open de overzichtspagina in de webshop zodra deze pagina en de subpagina’s gepubliceerd zijn. Klik op de kaarten om te controleren of ze de juiste subpagina openen.

De pagina waarop **Overview** staat, verschijnt niet als kaart in het eigen overzicht.

![Overview-instellingen op Desktop met de bovenliggende pagina, kaart-Template, aantal items per rij, paginatie en tussenruimte.](../../../assets/screenshots/components/overview/settings-responsive.nl.jpg)

![Twee Overview-kaarten naast elkaar met de titels Planten voor schaduw en Planten voor zon.](../../../assets/screenshots/components/overview/cards-preview.nl.jpg)

De kaart-Template haalt per kaart de titel uit de instellingen van de bijbehorende subpagina.

[Een pagina aanmaken en beheren](../../pages/manage-pages.md) · [Een klikbare afbeelding in een kaart gebruiken](../../editor/page-tags.md#een-klikbare-afbeelding-in-een-kaart-gebruiken)

## Subpagina’s overslaan

Selecteer **Overview** en open het tabblad met het tandwiel. Vul bij **PageOffset** in hoeveel subpagina’s je aan het begin wilt overslaan. Met **1** begint het overzicht bij de tweede subpagina. Gebruik **0** om bij de eerste te beginnen. Dit gebeurt vóór de paginering. Controleer in de CMS-preview welke kaart als eerste verschijnt.

![Het veld PageOffset op het tabblad met het tandwiel.](../../../assets/screenshots/components/overview/page-offset.nl.jpg)
