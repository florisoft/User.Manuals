# Text Editor

[Basis](README.md) · [English](../../../en/components/basic/text.md) · [Deutsch](../../../de/components/basic/text.md) · [Français](../../../fr/components/basic/text.md) · [Español](../../../es/components/basic/text.md)

Gebruik **Text Editor** als je uitgebreidere tekstopmaak nodig hebt, met bijvoorbeeld lijsten, links of placeholders. Je kunt tekst opmaken in de editor of schrijven in **Markdown**. Voor een gewone alinea of korte introductie is [Paragraph](../get-started/paragraph.md) de eenvoudigste keuze.

## Waar vind je dit onderdeel?

Open de pagina in de CMS-editor. Klik in de **Navigator** rechts op **Component toevoegen** naast de pagina of groep. Zoek op **Text Editor**. Zie [Onderdelen toevoegen en ordenen](../../editor/manage-components.md) als je die bediening nog niet kent.

![De tegel Text Editor in de componentkiezer, met de plusknop rechtsonder.](../../../assets/screenshots/components/text/picker.nl.jpg)

## Zo gebruik je het onderdeel

1. Voeg **Text Editor** toe op de plek waar de tekst hoort.
2. Voer de tekst in het inhoudsveld in.
3. Controleer in het paginavoorbeeld of de tekst goed leesbaar is en op de juiste plek staat.

## Het aantal regels per apparaat beperken

Selecteer **Text Editor** in de **Navigator**. Kies bovenaan **Desktop**, **Tablet** of **Mobile** en stel het aantal zichtbare regels in bij **Lines**. Laat het veld leeg als je geen eigen limiet wilt instellen. Controleer in de CMS-preview of de belangrijkste tekst op elk schermformaat zichtbaar blijft.

![In Text Editor staat het veld Lines onder de teksteditor, met Desktop, Tablet en Mobile bovenaan.](../../../assets/screenshots/components/text/lines.nl.jpg)

## Een placeholder invoegen

Een placeholder markeert de plek voor een waarde die per bezoeker kan verschillen. Met `{{AccountManager_Name}}` kun je bijvoorbeeld de naam van de accountmanager van de ingelogde klant opnemen.

1. Selecteer **Text Editor** in de **Navigator** en open het veld **Content**.
2. Kies in de keuzelijst boven het tekstveld de gewenste variabele, bijvoorbeeld **AccountManager_Name**.
3. Klik op **Invoegen** (**Insert** in de Engelse editor). De placeholder wordt achteraan toegevoegd en kan op een nieuwe regel staan.
4. Verplaats de placeholder naar de gewenste plek in je zin. Laat de variabelenaam en de dubbele accolades intact.
5. Controleer de tekst met een testaccount waarvoor die waarde is ingesteld. Bekijk ook hoe de zin eruitziet als de waarde ontbreekt.

Schrijf bijvoorbeeld `Uw accountmanager is {{AccountManager_Name}}.`. Met de fictieve naam *Alex Voorbeeld* wordt dat *Uw accountmanager is Alex Voorbeeld.*

![Onder Content staan de variabele AccountManager_Name en de knop Insert. In de zin staat de placeholder tussen dubbele accolades.](../../../assets/screenshots/components/text/placeholder.en.jpg)

## Voorbeeld

![Onder Content staat de voorbeeldtekst. De preview toont de tekst op de pagina.](../../../assets/screenshots/components/text/example.en.png)

1. Onder **Content** staat de voorbeeldtekst.
2. De preview toont de tekst op de pagina.
