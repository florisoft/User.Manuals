# Layout

[Basis](README.md) · [English](../../../en/components/basic/layout.md) · [Deutsch](../../../de/components/basic/layout.md) · [Français](../../../fr/components/basic/layout.md) · [Español](../../../es/components/basic/layout.md)

**Layout** is het basisblok waarmee je een pagina opbouwt. Je gebruikt het om onderdelen te groeperen, zoals een afbeelding naast tekst, of om een hele sectie een gezamenlijke achtergrond te geven. Je kunt ook meerdere Layouts in één Layout plaatsen. Zo verdeel je een sectie in blokken die elk hun eigen inhoud, breedte en indeling hebben.

**Tip: snel een pagina opzetten?** Gebruik onderdelen uit [Aan de slag](../get-started/README.md) en plaats ze in de Navigator direct onder de pagina. Met **Header**, **Paragraph** en **StockTiles** maak je een eenvoudige homepage zonder Layout. [Volg snelstartniveau 1](../../quickstart/level-1.md).

## Waar vind je dit onderdeel?

Open de pagina in de CMS-editor. Klik in de **Navigator** rechts op **Component toevoegen** naast de pagina of groep. Zoek op **Layout**. Zie [Onderdelen toevoegen en ordenen](../../editor/manage-components.md) als je die bediening nog niet kent.

![Componenttegel Layout met het pictogram in het midden en de plusknop rechtsonder.](../../../assets/screenshots/components/layout/picker.en.jpg)

De tegel **Layout** in de Engelse componentkiezer. Klik rechtsonder op de **+** om het onderdeel toe te voegen.

## Een sectie met sub-Layouts bouwen

1. Voeg op de pagina een **Layout** toe voor de hele sectie. Dit is de buitenste Layout.
2. Klik naast die Layout in de **Navigator** op **Component toevoegen**. Voeg daar nog een **Layout** toe.
3. Voeg op dezelfde manier een tweede sub-Layout toe naast de eerste. Controleer of beide één niveau inspringen onder de buitenste Layout.
4. Klik naast de eerste sub-Layout op **Component toevoegen** en voeg [Paragraph](../get-started/paragraph.md) toe voor een korte uitleg.
5. Voeg in de tweede sub-Layout [Image](../media/image.md) toe en kies een afbeelding. Gebruik [Header](../get-started/header.md) als je boven de uitleg ook een kop wilt plaatsen.

![De buitenste Layout staat boven twee sub-Layouts. De eerste bevat Paragraph en de tweede bevat Image.](../../../assets/screenshots/components/layout/nested-layouts.en.jpg)

Met de **buitenste Layout** stel je in hoe de sub-Layouts ten opzichte van elkaar staan. Selecteer een **sub-Layout** om de breedte van dat blok of de indeling van de inhoud erin te wijzigen.

**Tip: geef je Layouts een herkenbare naam.** Kies bovenin **Desktop**, selecteer de Layout en open het tabblad met het tandwiel. Vul bij **Identificatie naam** bijvoorbeeld *Introductie* of *Collectiefoto* in. De naam verschijnt in de **Navigator** naast het onderdeel. Zo vind je tussen meerdere sub-Layouts snel het juiste blok terug.

## Kiezen tussen Flexbox en Grid

Selecteer de buitenste Layout in de **Navigator** en open **Indeling** (**Layout** in de Engelse editor). Bij **Indelingstype** (**Layout type**) kies je **Flexbox** met het kolommenpictogram of **Grid** met het rasterpictogram.

| Indelingstype | Wanneer gebruik je het? |
| --- | --- |
| **Flexbox** | Voor een rij of kolom waarin de onderdelen elkaar volgen. Bijvoorbeeld een tekstblok naast een afbeelding, of een kop, tekst en knop onder elkaar. |
| **Grid** | Voor een raster waarin blokken over rijen en kolommen zijn verdeeld. Bijvoorbeeld meerdere categoriekaarten die regelmatig moeten uitlijnen. |

![Bij Layout type is Flexbox geselecteerd met het linker pictogram.](../../../assets/screenshots/components/layout/flex-type.en.jpg)

![Bij Layout type is Grid geselecteerd met het rechter pictogram.](../../../assets/screenshots/components/layout/grid-type.en.jpg)

Gebruik **Verdeling** om de onderdelen binnen de beschikbare ruimte te plaatsen en **Uitlijning** om de randen of middelpunten op één lijn te brengen.

Kies **Desktop**, **Tablet** of **Mobile** bovenaan de editor. Open **Indeling** en stel **Ruimte tussen onderdelen** in voor dat schermformaat. Kies **Uit**, **S**, **M**, **L** of **Aangepast**. Vul bij **Aangepast** bijvoorbeeld `16px` in. Klap het veld uit om de ruimte tussen rijen en kolommen apart in te stellen. Controleer het resultaat in de CMS-preview.

![Bij Ruimte tussen onderdelen staan Uit, S, M, L en Aangepast.](../../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

Bij **Flexbox** kies je met **Flexrichting** of de onderdelen naast of onder elkaar komen. Met **Terugloop** bepaal je of onderdelen naar een volgende regel mogen als er weinig ruimte is. Voor **Grid** kies je de uitlijning en afstanden in de rasterindeling. De Flexrichting en Terugloop horen bij Flexbox.

## De breedte van sub-Layouts verdelen

1. Selecteer de eerste sub-Layout in de **Navigator**.
2. Open **Indeling** en stel **Kolombreedte** in voor het gekozen schermformaat. Gebruik de schuifregelaar van **1** tot **12**.
3. Selecteer de volgende sub-Layout en stel daar de eigen waarde in. Gebruik gelijke waarden voor blokken die gelijk verdeeld moeten worden. Geef een blok een hogere waarde als het meer ruimte mag krijgen in dezelfde rij.
4. Bekijk de verhouding in de preview. De ruimte tussen de blokken en het beschikbare schermformaat beïnvloeden hoeveel ruimte elk blok werkelijk krijgt.

![De Kolombreedte-regelaar van de eerste sub-Layout staat in Flexbox op 8.](../../../assets/screenshots/components/layout/column-width-flex.nl.jpg)

Kies voor dit voorbeeld **Flexbox** in rijrichting. Stel de breedte van de sub-Layout met **Paragraph** in op **8** en die met **Image** op **4**. Zo krijgt de uitleg meer ruimte dan de afbeelding. Voor drie gelijke kaarten in **Grid** kun je kolommen **1–4**, **5–8** en **9–12** gebruiken.

### Een plek kiezen in Grid

Selecteer een sub-Layout onder een buitenste Layout van het type **Grid**. Open **Indeling** en klik bij **Kolombreedte** eerst op de beginkolom en daarna op de eindkolom. Kies bijvoorbeeld kolom **3** tot en met **10** om een blok van acht kolommen te centreren. Kies bovenaan **Tablet** of **Mobile** om de plek apart in te stellen. Controleer het resultaat in de CMS-preview.

![Bij Kolombreedte zijn de vakjes voor kolom 3 tot en met 10 geselecteerd.](../../../assets/screenshots/components/layout/grid-column-range.nl.jpg)

Staat de buitenste Layout direct onder de pagina? Kies in de instellingen van die Layout bij **Formaat** uit **S**, **M** en **L**. Layout heeft ook **Uit**. Selecteer een sub-Layout om onder **Indeling** de **Kolombreedte** binnen de sectie in te stellen.

![Bij Formaat van de buitenste Layout staan Uit, S, M en L. Uit is geselecteerd.](../../../assets/screenshots/components/layout/direct-size.nl.jpg)

## Een andere indeling op mobiel gebruiken

1. Kies bovenaan de editor **Desktop** en selecteer de buitenste Layout.
2. Open **Indeling** en kies bijvoorbeeld **Flexbox** met de rijrichting om twee blokken naast elkaar te tonen.
3. Kies bovenaan **Mobile** en open **Indeling** opnieuw voor diezelfde Layout.
4. Kies bij **Flexrichting** de kolomrichting met het pijltje omlaag. De blokken komen op mobiel onder elkaar.
5. Bekijk ook **Tablet**. Controleer op elk schermformaat de volgorde, tekstbreedte en ruimte tussen de onderdelen. Pas zo nodig de kolombreedte aan voor het geselecteerde formaat.

![In de mobiele instellingen is bij Flex direction de kolomrichting met het pijltje omlaag geselecteerd.](../../../assets/screenshots/components/layout/mobile-direction.en.jpg)

Heb je op **Tablet** of **Mobile** een eigen waarde ingevuld? Gebruik de terugzetknop naast die instelling om weer de waarde van het grotere scherm te volgen. **Tablet** volgt **Desktop**. **Mobile** volgt **Tablet** als daar een eigen waarde staat, en anders **Desktop**. Dit geldt ook voor instellingen zoals opvulling en marge.

Zie ook [Schermformaten en zichtbaarheid](../../editor/device-visibility.md) en [De opmaak van een onderdeel aanpassen](../../editor/component-styling.md).

**Tip: gebruik een Layout als spacer.** Voeg in een Flexbox-rij een lege sub-Layout toe tussen twee gevulde sub-Layouts. Geef de spacer bij **Kolombreedte** bijvoorbeeld **2** van de **12** delen en de twee andere blokken elk **5**. Wil je verticale witruimte, gebruik dan via het paletpictogram **Padding** voor ruimte binnen een onderdeel of **Margin** voor ruimte erbuiten. Controleer in de CMS-preview of de lege kolom op mobiel nog gewenst is.

**Tip: laat bezoekers op mobiel door je kolommen vegen.** Zet de Layouts in een **Slider** en plaats elk blok als afzonderlijke dia. Stel bijvoorbeeld **3** zichtbare dia’s in op Desktop en **1** op Mobile. Zo staan de blokken op desktop naast elkaar en kan de bezoeker op mobiel naar het volgende blok vegen. [Layouts in een Slider zetten](../navigation/slider.md#layouts-in-een-slider-zetten)

## Een link per taal instellen

1. Selecteer **Layout** in de **Navigator** en open **Link** in de instellingen.
2. Kies de gewenste taal via **Vertalingen bewerken**.
3. Vul **Linkadres** in de kolom van die taal in. Herhaal dit voor elke taal waarin de bestemming anders is.
4. Open het paginavoorbeeld in elke taal en klik op het blok om de bestemming te controleren.

![Twee verschillende linkadressen voor Nederlands en Duits in het vertaalscherm.](../../../assets/screenshots/components/layout/translated-link.en.jpg)

## Een kleurlaag over de achtergrond zetten

1. Selecteer de Layout en open het opmaaktabblad met het paletpictogram.
2. Open **Overlay properties** onder **Background** en kies bij **Overlay color** een kleur.
3. Stel **Overlay dekking** (**Overlay opacity**) in. Bij **0%** is de kleurlaag transparant en bij **100%** is ze volledig dekkend. Kies bijvoorbeeld **45%** en controleer of de tekst boven de afbeelding leesbaar blijft.

![De schuif voor Overlay opacity staat op 45 procent.](../../../assets/screenshots/components/layout/overlay-opacity.en.jpg)

## Een achtergrondvideo instellen

1. Open bij **Layout** de instellingen onder **Media**.
2. Kies een videobestand uit de mediabibliotheek of vul **Video URL** in als je een videolink gebruikt.
3. Kies zo nodig een **Voorvertoningsafbeelding** als die instelling beschikbaar is.
4. Open het paginavoorbeeld en controleer of de video zichtbaar is en de inhoud van het blok leesbaar blijft.

![Layout-instellingen voor Media met de knop Wijzig media, de positiepicker en het invoerveld Video URL.](../../../assets/screenshots/components/layout/background-video.nl.jpg)

## De positie van een achtergrondafbeelding instellen

Selecteer de **Layout** en open **Media** op het tabblad met de schuifregelaars. Kies bij **Wijzig media** een afbeelding. Klik of sleep bij **Positie** het punt naar de gewenste plek of voer **X %** en **Y %** in. Controleer in de CMS-preview welk deel van de afbeelding zichtbaar blijft.

![In de positiepicker staat het punt rechts van het midden.](../../../assets/screenshots/components/layout/background-position.nl.jpg)
