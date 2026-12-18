# Niveau 3 · Vind planten voor jouw plek

[Snel starten](README.md) · [English](../../en/quickstart/level-3.md) · [Deutsch](../../de/quickstart/level-3.md) · [Français](../../fr/quickstart/level-3.md) · [Español](../../es/quickstart/level-3.md)

Maak een assortimenthomepage met twee ingangen en een raster met uitgelichte producten. Links staan de uitleg en een knop naar zonplanten. Rechts staan een foto en een knop naar schaduwplanten. Op mobiel staan beide blokken onder elkaar. Daaronder staat op elk scherm het productraster. Leg een foto, de adressen van twee bestaande categoriepagina’s en een bestaand aanbod met producten klaar. Pas de voorbeeldteksten aan je assortiment aan.

## 1. Maak de pagina aan

1. Ga via **Content management (CMS)** naar **Pagina’s** en klik bovenaan op **+**.
2. Vul bij **Pagina Titel** *Vind planten voor jouw plek* in en controleer **Url**. Laat het veld voor de Template leeg en laat **Is zichtbaar in de navigatie** uitgevinkt voor deze oefenpagina.
3. Klik op **Submit**. Open de nieuwe pagina met de pijlknop bij de rij. [Een nieuwe pagina aanmaken](../pages/manage-pages.md#een-nieuwe-pagina-aanmaken)

## 2. Bouw de structuur in de Navigator

1. Klik naast de paginanaam op **Component toevoegen**. Zoek **Header**, klik op de **+** bij de tegel en selecteer de component. Vul **Vind planten voor jouw plek** in en kies **H1** bij **Heading level**.
2. Voeg naast de paginanaam een **Layout** toe onder de Header. Gebruik **Component toevoegen** naast deze Layout om er twee Layouts in te zetten. Beide sub-Layouts moeten even ver inspringen.
3. Voeg de onderdelen uit de tabel toe met **Component toevoegen** naast de juiste sub-Layout. Controleer de volgorde in de **Navigator**. [Layout](../components/basic/layout.md#een-sectie-met-sub-layouts-bouwen)

| Plek in de Navigator | Component | Wat je invult |
| --- | --- | --- |
| Eerste sub-Layout | **Paragraph** | *Hoeveel zon krijgt je tuin of balkon? Kies planten voor een zonnige plek of ontdek soorten die goed groeien in de schaduw.* |
| Eerste sub-Layout, onder de tekst | **Button** | **Bekijk zonplanten**, met je categoriepagina voor zonplanten als bestemming. |
| Tweede sub-Layout | **Image** | Kies via **Change image** een foto van planten op een schaduwrijke plek. [Image](../components/media/image.md) |
| Tweede sub-Layout, onder de foto | **Button** | **Bekijk schaduwplanten**, met je categoriepagina voor schaduwplanten als bestemming. |

**Tip:** geef de twee sub-Layouts een herkenbare naam, bijvoorbeeld *Planten voor zon* en *Planten voor schaduw*. Gebruik **Identificatie naam** op het tabblad met het tandwiel. Zo kies je straks bij het instellen van de kolombreedte makkelijk het juiste blok.

## 3. Stel de indeling in per schermformaat

1. Kies **Desktop** bovenaan de editor en selecteer de buitenste Layout. Open **Indeling**, stel **Indelingstype** in op **Flexbox** en kies bij **Flexrichting** de rijrichting.
2. Selecteer de eerste sub-Layout en open **Indeling**. Zet **Kolombreedte** op **8**. Zet die van de tweede sub-Layout op **4**. Selecteer de buitenste Layout als je de breedte van de hele sectie wilt aanpassen. Kies dan **Formaat**.
3. Stel voor beide sub-Layouts **Flexbox** en de kolomrichting in, zodat elke knop onder zijn eigen tekst of foto staat. Controleer in de desktoppreview of het tekstblok meer ruimte krijgt dan het fotoblok.
4. Kies **Mobile**, selecteer opnieuw de buitenste Layout en kies bij **Flexrichting** de kolomrichting met het pijltje omlaag. Controleer of het tekstblok boven het fotoblok komt te staan. Kijk ook bij **Tablet** of beide blokken genoeg ruimte hebben. [Een andere indeling op mobiel gebruiken](../components/basic/layout.md#een-andere-indeling-op-mobiel-gebruiken)



Wil je dat een knop op mobiel de beschikbare breedte vult? Selecteer **Button** op **Mobile** en zet **FullWidth** aan. Controleer beide knoppen in de mobiele preview.

Wil je een eigen instelling op **Mobile** terugzetten? Gebruik de terugzetknop naast die instelling. Mobile volgt daarna Tablet als je daar een eigen waarde hebt ingesteld, en anders Desktop.

Staan de twee blokken op **Mobile** te dicht op elkaar? Selecteer de buitenste Layout, open **Indeling** en pas **Ruimte tussen onderdelen** aan. Controleer de nieuwe afstand in de mobiele CMS-preview.

![Bij Ruimte tussen onderdelen staan Uit, S, M, L en Aangepast.](../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

## 4. Licht producten uit met ProductsDisplay

1. Klik in de **Navigator** op **Component toevoegen** naast de paginanaam. Voeg **ProductsDisplay** toe en zet het onder de buitenste Layout, op hetzelfde niveau als die Layout.
2. Selecteer **ProductsDisplay**. Klik in het paginavoorbeeld op **Aanbod**, onder **Kies een aanbod voor deze productweergave**.
3. Kies het aanbod dat je wilt uitlichten en klik op **Aanbod opslaan als productweergave**. Controleer daarna bij **QueryParams** of de filters van je aanbod worden getoond. [Een aanbod kiezen en opslaan](../components/get-started/products-display.md#een-aanbod-kiezen-en-opslaan)
4. Geef het onderdeel de titel **Uitgelichte planten**. Zet **AantalPartijen** op **3** en kies bij **Layout** voor **Grid**. Laat **Formaat** op de standaardwaarde staan. Een partij is een groep producten in het aanbod.

![De knop Aanbod staat in het paginavoorbeeld onder Kies een aanbod voor deze productweergave.](../../assets/screenshots/components/products-display/offer-picker.nl.jpg)

## 5. Bekijk en bewaar

1. Open beide knoppen in het paginavoorbeeld en controleer of ze elk naar de juiste categorie leiden.
2. Controleer op **Desktop** en **Mobile** of de gekozen producten onder de twee blokken verschijnen en of de kaarten leesbaar zijn.
3. Klik op **Opslaan** bij het diskettepictogram. Je assortimenthomepage staat als concept in het CMS. [Opslaan en publiceren](../pages/save-publish.md)
