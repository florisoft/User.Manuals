# Stufe 3 · Pflanzen für Ihren Standort finden

[Schnellstart](README.md) · [Nederlands](../../nl/quickstart/level-3.md) · [English](../../en/quickstart/level-3.md) · [Français](../../fr/quickstart/level-3.md) · [Español](../../es/quickstart/level-3.md)

Erstellen Sie eine Katalog-Startseite mit zwei Einstiegen ins Sortiment und einem Raster mit ausgewählten Produkten. Links stehen eine Einführung und eine Schaltfläche zu Pflanzen für sonnige Standorte. Rechts stehen ein Foto und eine Schaltfläche zu Schattenpflanzen. Auf dem Smartphone stehen die Bereiche untereinander. Das Produktraster erscheint auf allen Bildschirmgrößen darunter. Halten Sie ein Foto, die Adressen zweier vorhandener Kategorieseiten und ein vorhandenes Angebot mit Produkten bereit. Passen Sie die Beispieltexte an Ihr Sortiment an.

## 1. Seite anlegen

1. Öffnen Sie unter **Content management (CMS)** den Bereich **Seiten** und klicken Sie oberhalb der Seitenliste auf **+**.
2. Geben Sie unter **Seite Titel** *Pflanzen für Ihren Standort finden* ein und prüfen Sie **URL**. Lassen Sie **Vorlage auswählen (optional)** leer und **In der Navigation sichtbar** für diese Übungsseite deaktiviert.
3. Klicken Sie auf **Senden**. Öffnen Sie die neue Seite über die Pfeilschaltfläche in ihrer Zeile. [Eine neue Seite anlegen](../pages/manage-pages.md#eine-neue-seite-anlegen)

## 2. Struktur im Navigator aufbauen

1. Klicken Sie neben dem Seitennamen auf die Schaltfläche zum Hinzufügen einer Komponente. Suchen Sie **Header**, klicken Sie auf **+** auf der Kachel und wählen Sie die Komponente aus. Geben Sie **Pflanzen für Ihren Standort finden** ein und wählen Sie unter **Heading level** **H1**.
2. Fügen Sie über dieselbe Schaltfläche neben dem Seitennamen ein **Layout** unterhalb des Headers hinzu. Verwenden Sie die Schaltfläche neben diesem Layout, um darin zwei weitere Layouts anzulegen. Beide verschachtelten Layouts sollen gleich weit eingerückt sein.
3. Fügen Sie die Komponenten aus der Tabelle über die Schaltfläche neben dem jeweiligen verschachtelten Layout hinzu. Prüfen Sie die Reihenfolge im **Navigator**. [Layout](../components/basic/layout.md#einen-abschnitt-mit-verschachtelten-layouts-aufbauen)

| Position im Navigator | Komponente | Eingabe |
| --- | --- | --- |
| Erstes verschachteltes Layout | **Paragraph** | *Wie viel Sonne bekommen Ihr Garten oder Balkon? Wählen Sie Pflanzen für sonnige Plätze oder entdecken Sie Sorten, die im Schatten gut wachsen.* |
| Erstes Layout, unter dem Text | **Button** | **Pflanzen für sonnige Plätze entdecken**, verlinkt auf die passende Kategorieseite. |
| Zweites verschachteltes Layout | **Image** | Wählen Sie über **Bild ändern** ein Foto mit Pflanzen an einem schattigen Standort. [Image](../components/media/image.md) |
| Zweites Layout, unter dem Foto | **Button** | **Schattenpflanzen entdecken**, verlinkt auf die passende Kategorieseite. |

**Tipp:** Geben Sie den beiden verschachtelten Layouts aussagekräftige Namen, etwa *Pflanzen für sonnige Plätze* und *Schattenpflanzen*. Nutzen Sie **Identifikationsname** auf der Registerkarte mit dem Zahnradsymbol. So finden Sie beim Einstellen der Breite den richtigen Block.

## 3. Layout für die Bildschirmgrößen einstellen

1. Wählen Sie oben im Editor **Desktop** und dann das äußere Layout. Öffnen Sie **Layout**, stellen Sie **Layouttyp** auf **Flexbox** und wählen Sie unter **Flex-Richtung** die Zeilenrichtung.
2. Wählen Sie das erste verschachtelte Layout, öffnen Sie **Layout** und setzen Sie **Spaltenbreite** auf **8**. Geben Sie dem zweiten Layout den Wert **4**. Um die Breite des gesamten Abschnitts zu ändern, wählen Sie das äußere Layout und verwenden Sie **Größe**.
3. Stellen Sie beide verschachtelten Layouts auf **Flexbox** und wählen Sie die Spaltenrichtung. So steht jede Schaltfläche unter dem zugehörigen Text oder Foto. Prüfen Sie in der Desktopvorschau, ob der Textbereich mehr Platz erhält als das Foto.
4. Wählen Sie **Mobilgerät** und erneut das äußere Layout. Stellen Sie unter **Flex-Richtung** mit dem Abwärtspfeil die Spaltenrichtung ein. Prüfen Sie, ob der Textbereich über dem Fotobereich erscheint. Prüfen Sie auch unter **Tablet**, ob beide genug Platz haben. [Ein anderes Layout für Smartphones einstellen](../components/basic/layout.md#ein-anderes-layout-für-smartphones-einstellen)



Soll eine Schaltfläche auf Mobilgeräten die verfügbare Breite ausfüllen? Wählen Sie **Button** in der mobilen Ansicht und aktivieren Sie **FullWidth**. Prüfen Sie beide Schaltflächen in der mobilen Vorschau.

Um eine Einstellung für Mobilgeräte zurückzusetzen, verwenden Sie die Schaltfläche neben der Einstellung. Das Mobilgerät übernimmt dann den Tablet-Wert, falls vorhanden, sonst den Desktop-Wert.

Stehen die beiden Blöcke auf dem **Mobilgerät** zu dicht beieinander? Wählen Sie das äußere Layout, öffnen Sie **Layout** und passen Sie den Abstand zwischen Elementen an. Prüfen Sie den Abstand in der mobilen CMS-Vorschau.

![Die niederländische Abstandseinstellung zeigt Aus, S, M, L und Benutzerdefiniert.](../../assets/screenshots/components/layout/gap-mobile.nl.jpg)

## 4. Produkte mit ProductsDisplay hervorheben

1. Klicken Sie im **Navigator** neben dem Seitennamen auf die Schaltfläche zum Hinzufügen einer Komponente. Fügen Sie **ProductsDisplay** unter dem äußeren Layout auf derselben Ebene hinzu.
2. Wählen Sie **ProductsDisplay** aus. Klicken Sie in der Seitenvorschau auf die Schaltfläche zur Angebotsauswahl. In der niederländischen Vorschau heißt sie **Aanbod**.
3. Wählen Sie das gewünschte Angebot und klicken Sie auf **Angebot in Produktanzeige speichern**. Prüfen Sie unter **QueryParams**, ob die Filter Ihres Angebots angezeigt werden. [Angebot auswählen und speichern](../components/get-started/products-display.md#angebot-auswählen-und-speichern)
4. Geben Sie **Ausgewählte Pflanzen** als Titel ein. Stellen Sie **AantalPartijen** auf **3** und wählen Sie unter **Layout** **Raster**. Behalten Sie den Standardwert für **Größe** bei. Eine Partie ist eine Gruppe von Produkten im Sortiment des Webshops.

![In der niederländischen Seitenvorschau öffnet Aanbod die Angebotsauswahl.](../../assets/screenshots/components/products-display/offer-picker.nl.jpg)

## 5. Vorschau prüfen und speichern

1. Klicken Sie in der Vorschau auf beide Schaltflächen und prüfen Sie, ob sie jeweils die richtige Kategorie öffnen.
2. Prüfen Sie unter **Desktop** und **Mobilgerät**, ob die ausgewählten Produkte unter den beiden Bereichen erscheinen und die Karten gut lesbar sind.
3. Klicken Sie auf **Speichern** (Diskettensymbol). Ihre Katalog-Startseite ist als Entwurf im CMS gespeichert. [Speichern und veröffentlichen](../pages/save-publish.md)
