# Layout

[Base](README.md) · [Nederlands](../../../nl/components/basic/layout.md) · [English](../../../en/components/basic/layout.md) · [Français](../../../fr/components/basic/layout.md) · [Español](../../../es/components/basic/layout.md)

**Layout** ist der Baustein für den Seitenaufbau. Gruppieren Sie damit Komponenten, etwa ein Bild neben einem Text, oder geben Sie einem ganzen Abschnitt einen gemeinsamen Hintergrund. In einem Layout können Sie mehrere weitere Layouts unterbringen. Jeder Block kann dann eigene Inhalte, eine eigene Breite und eine eigene Anordnung haben.

**Tipp: Möchten Sie schnell eine Seite erstellen?** Wählen Sie Komponenten aus [Erste Schritte](../get-started/README.md) und fügen Sie sie im Navigator direkt unter der Seite hinzu. Mit **Header**, **Paragraph** und **StockTiles** erstellen Sie eine einfache Startseite ohne Layout. [Zum Schnellstart für Stufe 1](../../quickstart/level-1.md).

## Komponente finden

Öffnen Sie die Seite im CMS-Editor. Klicken Sie rechts im **Navigator** auf die Schaltfläche zum Hinzufügen einer Komponente neben der Seite oder Gruppe. Suchen Sie **Layout** und klicken Sie unten rechts auf der Kachel auf **+**. [Komponenten hinzufügen und anordnen](../../editor/manage-components.md)

![Layout-Kachel in der Komponentenauswahl mit Symbol in der Mitte und Plus-Schaltfläche unten rechts.](../../../assets/screenshots/components/layout/picker.en.jpg)

## Einen Abschnitt mit verschachtelten Layouts aufbauen

1. Fügen Sie der Seite für den gesamten Abschnitt ein **Layout** hinzu. Dieses ist das äußere Layout.
2. Klicken Sie im **Navigator** auf die Schaltfläche zum Hinzufügen einer Komponente neben diesem Layout. Fügen Sie darin ein weiteres **Layout** hinzu.
3. Fügen Sie auf dieselbe Weise ein zweites verschachteltes Layout neben dem ersten hinzu. Prüfen Sie, ob beide eine Ebene unter dem äußeren Layout eingerückt sind.
4. Klicken Sie auf die Schaltfläche zum Hinzufügen neben dem ersten verschachtelten Layout und fügen Sie einen [Paragraph](../get-started/paragraph.md) für eine kurze Erklärung hinzu.
5. Fügen Sie dem zweiten verschachtelten Layout ein [Image](../media/image.md) hinzu und wählen Sie ein Bild. Wenn Sie eine Überschrift über der Erklärung möchten, fügen Sie außerdem einen [Header](../get-started/header.md) hinzu.

![Das äußere Layout enthält zwei verschachtelte Layouts. Das erste enthält Paragraph und das zweite Image.](../../../assets/screenshots/components/layout/nested-layouts.en.jpg)

Im **äußeren Layout** legen Sie fest, wie die verschachtelten Layouts zueinander angeordnet sind. Wählen Sie ein **verschachteltes Layout** aus, um seine Breite oder die Anordnung seines Inhalts zu ändern.

**Tipp: Geben Sie Ihren Layouts aussagekräftige Namen.** Wählen Sie oben **Desktop**, wählen Sie das Layout aus und öffnen Sie die Registerkarte mit dem Zahnradsymbol. Tragen Sie unter **Identifikationsname** etwa *Einführung* oder *Kollektionsfoto* ein. Der Name erscheint im **Navigator** neben der Komponente. So finden Sie das richtige verschachtelte Layout schneller.

## Zwischen Flexbox und Grid wählen

Wählen Sie das äußere Layout im **Navigator** und öffnen Sie in seinen Einstellungen **Layout**. Wählen Sie unter **Layouttyp** das Spaltensymbol für **Flexbox** oder das Rastersymbol für **Raster**.

| Layouttyp | Verwendung |
| --- | --- |
| **Flexbox** | Elemente in einer Zeile oder Spalte anordnen. Setzen Sie beispielsweise einen Textblock neben ein Bild oder stapeln Sie Überschrift, Text und Schaltfläche. |
| **Raster** | Blöcke in Zeilen und Spalten eines Rasters anordnen. So können Sie etwa mehrere Kategoriekarten gleichmäßig ausrichten. |

![Unter Layout type ist Flexbox über das linke Symbol ausgewählt.](../../../assets/screenshots/components/layout/flex-type.en.jpg)

![Unter Layout type ist Grid über das rechte Symbol ausgewählt.](../../../assets/screenshots/components/layout/grid-type.en.jpg)

Mit **Verteilung** verteilen Sie Elemente im verfügbaren Platz. Mit **Ausrichtung** richten Sie ihre Kanten oder Mittelpunkte aus.

Wählen Sie oben im Editor **Desktop**, **Tablet** oder **Mobilgerät**. Öffnen Sie **Layout** und stellen Sie den Abstand zwischen Elementen für die gewählte Bildschirmgröße ein. Wählen Sie **Aus**, **S**, **M**, **L** oder **Benutzerdefiniert**. Geben Sie unter **Benutzerdefiniert** beispielsweise `16px` ein. Klappen Sie das Feld aus, um Zeilen- und Spaltenabstand einzeln einzustellen. Prüfen Sie das Ergebnis in der CMS-Vorschau.

![Die niederländische Abstandseinstellung zeigt Aus, S, M, L und Benutzerdefiniert.](../../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

Bei **Flexbox** ordnen Sie Elemente mit **Flex-Richtung** neben- oder untereinander an. Über **Zeilenumbruch** legen Sie fest, ob Elemente bei wenig Platz in eine neue Zeile wechseln dürfen. Bei **Raster** legen Sie die Ausrichtung und Abstände für das Raster fest.

## Die Breite zwischen verschachtelten Layouts aufteilen

1. Wählen Sie das erste verschachtelte Layout im **Navigator**.
2. Öffnen Sie **Layout** und stellen Sie mit dem Regler **Spaltenbreite** einen Wert von **1** bis **12** für die gewählte Bildschirmgröße ein.
3. Wählen Sie das nächste verschachtelte Layout und geben Sie ihm einen eigenen Wert. Verwenden Sie gleiche Werte, wenn Blöcke gleich viel Platz erhalten sollen. Geben Sie einem Block einen größeren Wert, wenn er mehr Platz in derselben Zeile einnehmen soll.
4. Prüfen Sie die Proportionen in der Vorschau. Die Abstände zwischen den Blöcken und die verfügbare Bildschirmbreite beeinflussen, wie viel Platz jeder Block erhält.

Die Abbildungen zeigen **Kolombreedte**, die niederländische Bezeichnung für **Spaltenbreite**.

![Die Spaltenbreite des ersten verschachtelten Layouts steht in Flexbox auf 8.](../../../assets/screenshots/components/layout/column-width-flex.nl.jpg)

Verwenden Sie für dieses Beispiel eine **Flexbox**-Zeile. Geben Sie dem verschachtelten Layout mit **Paragraph** den Wert **8** und dem Layout mit **Image** den Wert **4**. Die Erklärung erhält so mehr Platz als das Bild. Für drei gleich breite Karten im **Raster** können Sie die Spalten **1–4**, **5–8** und **9–12** verwenden.

### Einen Block im Raster positionieren

Wählen Sie ein verschachteltes Layout unter einem äußeren Layout vom Typ **Raster**. Öffnen Sie **Layout** und wählen Sie bei der Spaltenbreite zuerst die Anfangsspalte und dann die Endspalte. Wählen Sie zum Beispiel die Spalten **3** bis **10**, um einen Block mit acht Spalten zu zentrieren. Wechseln Sie oben zu **Tablet** oder **Mobilgerät**, um die Position gesondert einzustellen. Prüfen Sie das Ergebnis in der CMS-Vorschau.

![In den niederländischen Einstellungen zur Spaltenbreite sind die Spalten 3 bis 10 ausgewählt.](../../../assets/screenshots/components/layout/grid-column-range.nl.jpg)

Wählen Sie in den Einstellungen eines äußeren Layouts direkt unter der Seite unter **Größe** **S**, **M** oder **L**. Für Layout gibt es auch **Aus**. Um den Platz im Abschnitt aufzuteilen, wählen Sie ein verschachteltes Layout und stellen Sie unter **Layout** die **Spaltenbreite** ein.

![Für das äußere Layout zeigt die niederländische Größeneinstellung Aus, S, M und L. Aus ist ausgewählt.](../../../assets/screenshots/components/layout/direct-size.nl.jpg)

## Ein anderes Layout für Smartphones einstellen

1. Wählen Sie oben im Editor **Desktop** und dann das äußere Layout.
2. Öffnen Sie **Layout** und wählen Sie zum Beispiel für zwei Blöcke nebeneinander **Flexbox** mit Zeilenrichtung.
3. Wählen Sie oben **Mobilgerät** und öffnen Sie für dieselbe Komponente wieder **Layout**.
4. Wählen Sie unter **Flex-Richtung** mit dem Abwärtspfeil die Spaltenrichtung. Die Blöcke stehen auf dem Smartphone untereinander.
5. Prüfen Sie auch **Tablet**. Kontrollieren Sie bei jeder Größe Reihenfolge, Textbreite und Abstände. Passen Sie bei Bedarf die relative Breite für die gewählte Größe an.

![Unter Flex direction ist in den mobilen Einstellungen der Abwärtspfeil für die Spaltenrichtung ausgewählt.](../../../assets/screenshots/components/layout/mobile-direction.en.jpg)

Haben Sie für **Tablet** oder **Mobilgerät** einen eigenen Wert eingestellt? Nutzen Sie die Schaltfläche zum Zurücksetzen neben der Einstellung. **Tablet** übernimmt dann den Wert von **Desktop**. **Mobilgerät** übernimmt den Tablet-Wert, wenn dort ein eigener Wert eingestellt ist, sonst den Desktop-Wert. Das gilt auch für Innen- und Außenabstände.

Siehe auch [Bildschirmgrößen und Sichtbarkeit](../../editor/device-visibility.md) und [Eine Komponente gestalten](../../editor/component-styling.md).

**Tipp: Verwenden Sie ein Layout als Abstandhalter.** Fügen Sie in einer Flexbox-Zeile zwischen zwei gefüllten Layouts ein leeres verschachteltes Layout hinzu. Geben Sie dem Abstandhalter unter **Spaltenbreite** beispielsweise **2** von **12** Einheiten und den anderen Blöcken jeweils **5**. Für vertikalen Platz verwenden Sie auf der Registerkarte mit dem Palettensymbol den **Innenabstand** innerhalb einer Komponente oder den Außenabstand außerhalb. Prüfen Sie in der CMS-Vorschau, ob die leere Spalte auf dem Smartphone sinnvoll ist.

**Tipp: Lassen Sie Besucher auf dem Smartphone durch die Spalten wischen.** Fügen Sie Ihre Layouts in einen **Slider** ein und verwenden Sie einen Block pro Folie. Stellen Sie beispielsweise **3** sichtbare Folien für Desktop und **1** für Mobilgeräte ein. So stehen die Blöcke auf dem Computer nebeneinander und auf dem Smartphone kann man zum nächsten Block wischen. [Layouts in einen Slider einfügen](../navigation/slider.md#layouts-in-einen-slider-einfügen)

## Einen Link pro Sprache festlegen

1. Wählen Sie **Layout** im **Navigator** und öffnen Sie **Link** in den Einstellungen.
2. Wählen Sie unter **Übersetzungen bearbeiten** die Sprache.
3. Geben Sie unter **Linkadresse** das Ziel in der Spalte für diese Sprache ein. Wiederholen Sie das für jede Sprache, die ein anderes Ziel benötigt.
4. Öffnen Sie die Vorschau in jeder Sprache und klicken Sie auf den Block, um das Ziel zu prüfen.

![In der Übersetzungsansicht sind verschiedene Linkadressen für Niederländisch und Deutsch eingetragen.](../../../assets/screenshots/components/layout/translated-link.en.jpg)

## Eine Farbebene über den Hintergrund legen

1. Wählen Sie das Layout aus und öffnen Sie über das Palettensymbol die Registerkarte für die Gestaltung.
2. Öffnen Sie unter **Hintergrund** die **Overlay-Eigenschaften** und wählen Sie eine **Overlay-Farbe**.
3. Stellen Sie **Overlay-Deckkraft** ein. Bei **0 %** ist die Farbebene transparent, bei **100 %** vollständig deckend. Probieren Sie **45 %** aus und prüfen Sie, ob Text über dem Bild lesbar bleibt.

![Der Schieberegler Overlay opacity steht auf 45 Prozent.](../../../assets/screenshots/components/layout/overlay-opacity.en.jpg)

## Ein Hintergrundvideo einstellen

1. Öffnen Sie **Media** in den **Layout**-Einstellungen.
2. Wählen Sie über **Medien ändern** eine Videodatei in der Mediathek oder geben Sie für einen Videolink eine **Video-URL** ein.
3. Wählen Sie bei Bedarf ein **Vorschaubild**, sofern die Einstellung verfügbar ist.
4. Prüfen Sie in der Vorschau, ob das Video erscheint und der Inhalt des Blocks lesbar bleibt.

![Die niederländischen Medieneinstellungen von Layout zeigen die Schaltfläche für den Medienwechsel, die Positionsauswahl und das Feld für die Video-URL.](../../../assets/screenshots/components/layout/background-video.nl.jpg)

## Ein Hintergrundbild positionieren

Wählen Sie das **Layout** und öffnen Sie **Medien** im Tab mit den Reglern. Wählen Sie über die Schaltfläche für den Medienwechsel ein Bild aus. Klicken oder ziehen Sie die Markierung im Positionsfeld an die gewünschte Stelle oder geben Sie **X %** und **Y %** ein. Prüfen Sie in der CMS-Vorschau, welcher Teil des Bildes sichtbar bleibt.

![Die Markierung im Positionsfeld steht rechts von der Mitte.](../../../assets/screenshots/components/layout/background-position.nl.jpg)
