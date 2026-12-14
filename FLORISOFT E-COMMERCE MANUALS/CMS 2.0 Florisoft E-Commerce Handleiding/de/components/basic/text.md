# Text Editor

[Base](README.md) · [Nederlands](../../../nl/components/basic/text.md) · [English](../../../en/components/basic/text.md) · [Français](../../../fr/components/basic/text.md) · [Español](../../../es/components/basic/text.md)

Verwenden Sie **Text Editor** für zusätzliche Formatierungsoptionen wie Listen, Links oder Platzhalter. Sie können den Text im Editor formatieren oder in **Markdown** schreiben. Für einen einfachen Absatz oder eine kurze Einführung ist [Paragraph](../get-started/paragraph.md) der einfachste Einstieg.

## Komponente finden

Öffnen Sie die Seite im CMS-Editor. Klicken Sie rechts im **Navigator** auf die Schaltfläche zum Hinzufügen einer Komponente neben der Seite oder Gruppe. Suchen Sie **Text Editor** und klicken Sie unten rechts auf der Kachel auf **+**. [Komponenten hinzufügen und anordnen](../../editor/manage-components.md)

![Kachel Text Editor in der niederländischen Komponentenauswahl mit der Plusschaltfläche unten rechts.](../../../assets/screenshots/components/text/picker.nl.jpg)

## Text eingeben

1. Fügen Sie **Text Editor** an der gewünschten Stelle hinzu.
2. Schreiben Sie Ihren Text in das Inhaltsfeld.
3. Prüfen Sie in der Vorschau, ob der Text lesbar ist und an der richtigen Stelle erscheint.

## Zeilenzahl je Gerät begrenzen

Wählen Sie **Text Editor** im **Navigator**. Wählen Sie oben **Desktop**, **Tablet** oder **Mobilgerät** und geben Sie unter **Lines** die Zahl der sichtbaren Zeilen an. Lassen Sie das Feld leer, wenn Sie für das Gerät keinen eigenen Wert festlegen möchten. Prüfen Sie in der CMS-Vorschau, ob der wichtigste Text auf jeder Bildschirmgröße sichtbar bleibt.

![In Text Editor steht das Feld Lines unter dem Textfeld. Oben sind Desktop, Tablet und Mobile zu sehen.](../../../assets/screenshots/components/text/lines.nl.jpg)

## Einen Platzhalter einfügen

Ein Platzhalter markiert eine Stelle im Text für einen Wert, der je nach Besucher unterschiedlich sein kann. Mit `{{AccountManager_Name}}` können Sie etwa den Namen der Ansprechperson für das angemeldete Kundenkonto anzeigen.

1. Wählen Sie **Text Editor** im **Navigator** und öffnen Sie **Inhalt**.
2. Wählen Sie in der Liste über dem Textfeld die gewünschte Variable, etwa **AccountManager_Name**.
3. Klicken Sie auf **Insert**. Der Platzhalter wird am Ende eingefügt und kann in einer neuen Zeile erscheinen.
4. Verschieben Sie den Platzhalter an die gewünschte Stelle im Satz. Lassen Sie den Variablennamen und die doppelten geschweiften Klammern stehen.
5. Prüfen Sie den Text mit einem Testkonto, für das der Platzhalter einen Wert hat. Prüfen Sie auch, wie der Satz aussieht, wenn der Wert fehlt.

Schreiben Sie zum Beispiel `Ihre Ansprechperson ist {{AccountManager_Name}}.`. Mit dem fiktiven Namen *Alex Beispiel* erscheint *Ihre Ansprechperson ist Alex Beispiel.*

![Unter Content stehen die Variable AccountManager_Name und Insert über einem Satz mit dem Platzhalter in doppelten geschweiften Klammern.](../../../assets/screenshots/components/text/placeholder.en.jpg)

## Beispiel

![Unter Content ist der Beispieltext eingetragen. Die Vorschau zeigt ihn auf der Seite.](../../../assets/screenshots/components/text/example.en.png)
