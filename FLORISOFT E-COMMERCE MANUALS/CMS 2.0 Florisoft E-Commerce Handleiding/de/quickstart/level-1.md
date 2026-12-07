# Stufe 1 · Was ist gerade verfügbar?

[Schnellstart](README.md) · [Nederlands](../../nl/quickstart/level-1.md) · [English](../../en/quickstart/level-1.md) · [Français](../../fr/quickstart/level-1.md) · [Español](../../es/quickstart/level-1.md)

Erstellen Sie eine einfache Startseite für eine Gärtnerei. Besucher erfahren in einem Satz, was Sie anbauen, und sehen den verfügbaren Bestand als Kacheln. Verwenden Sie einen Webshop, in dem bereits Ware verfügbar ist.

**Tipp:** Für diese Startseite brauchen Sie kein Layout. Wählen Sie die Komponenten aus [Erste Schritte](../components/get-started/README.md) und fügen Sie sie direkt unter der Seite hinzu. In der Vorschau stehen sie in der Reihenfolge des Navigators untereinander.

## 1. Seite anlegen

1. Öffnen Sie unter **Content management (CMS)** den Bereich **Seiten** und klicken Sie oberhalb der Seitenliste auf **+**.
2. Geben Sie unter **Seite Titel** *Was ist gerade verfügbar?* ein und prüfen Sie **URL**. Lassen Sie **Vorlage auswählen (optional)** leer und **In der Navigation sichtbar** für diese Übungsseite deaktiviert.
3. Klicken Sie auf **Senden**. Öffnen Sie die neue Seite über die Pfeilschaltfläche in ihrer Zeile. [Eine neue Seite anlegen](../pages/manage-pages.md#eine-neue-seite-anlegen)

## 2. Drei Komponenten hinzufügen

Eine Komponente ist ein Teil Ihrer Seite, etwa eine Überschrift oder eine Schaltfläche. Verwenden Sie den **Navigator** rechts, um Komponenten hinzuzufügen.

1. Klicken Sie auf die Schaltfläche zum Hinzufügen einer Komponente neben dem Seitennamen.
2. Suchen Sie nach dem Komponentennamen und klicken Sie auf **+** auf der Kachel.
3. Wählen Sie die neue Komponente im Navigator aus und füllen Sie sie nach der Tabelle aus. Wiederholen Sie das für jede Komponente.

![Rechts befindet sich der Navigator. Die Markierung 1 zeigt den Seitennamen.](../../assets/screenshots/guides/navigator.nl.png)

| Reihenfolge | Komponente | Eingabe |
| --- | --- | --- |
| 1 | **Header** | **Was ist gerade verfügbar?**. Wählen Sie **H1** unter **Heading level**. |
| 2 | **Paragraph** | *Wir ziehen Gartenpflanzen. Hier sehen Sie, was gerade verfügbar ist.* Lassen Sie **Column count** auf **1**. |
| 3 | **StockTiles** | Öffnen Sie die Einstellungen der Komponente und behalten Sie den Standardwert für **Größe** bei. Die Kacheln zeigen den verfügbaren Bestand Ihres Webshops. |

Passen Sie *Gartenpflanzen* bei Bedarf an Ihren Betrieb an.

![Unter Size stellen Sie die Größe von StockTiles ein. Die Vorschau zeigt die Bestandskacheln unter der Überschrift.](../../assets/screenshots/components/stock-tiles/example.en.png)

## 3. Vorschau prüfen und speichern

1. Prüfen Sie, ob die Bestandskacheln unter dem Absatz erscheinen. Wählen Sie oben im Editor **Mobilgerät**. Prüfen Sie, ob die Kacheln gut lesbar und leicht anzutippen sind.
2. Klicken Sie in der Vorschau auf eine Kachel und prüfen Sie, ob sie das passende Sortiment öffnet. [StockTiles](../components/get-started/stock-tiles.md)
3. Klicken Sie auf **Speichern** (Diskettensymbol). Ihre erste Startseite ist als Entwurf im CMS gespeichert. [Speichern und veröffentlichen](../pages/save-publish.md)

Falls Ihr Übungsshop noch keinen Bestand hat, verwenden Sie einen [Button](../components/navigation/button.md) mit der Beschriftung **Verfügbare Pflanzen ansehen** und verlinken Sie ihn mit Ihrer vorhandenen Sortimentsseite.

## Zusatzübung · Öffnungszeiten in der Fußzeile eintragen

Sie können die Öffnungszeiten zentral für alle Seiten ändern, die dieselbe Fußzeile verwenden. Probieren Sie es in Ihrem Fußzeilenentwurf aus.

1. Wählen Sie im CMS-Menü **Edit footer** und dann im Navigator **Footer**. Fehlt die Komponente, fügen Sie sie in **Container (footer)** hinzu. [Footer hinzufügen und einrichten](../components/navigation/footer.md)
2. Öffnen Sie **Opening hours** und tragen Sie unter **Titel** *Öffnungszeiten* ein. Geben Sie links *Montag* und rechts *09:00–16:00* ein.
3. Prüfen Sie die Öffnungszeiten am unteren Rand der Vorschau. Klicken Sie auf **Speichern**, um den Entwurf zu sichern.
