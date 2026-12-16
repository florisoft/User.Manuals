# Overview

[Erweitert](README.md) · [Nederlands](../../../nl/components/advanced/overview.md) · [English](../../../en/components/advanced/overview.md) · [Français](../../../fr/components/advanced/overview.md) · [Español](../../../es/components/advanced/overview.md)

Verwenden Sie **Overview**, um die Unterseiten einer oder mehrerer CMS-Seiten als Karten anzuzeigen. Erstellen Sie zum Beispiel eine Inspirationsseite mit einer Karte pro Thema.

## Overview hinzufügen

Öffnen Sie die Seite im CMS-Editor. Klicken Sie im **Navigator** neben der Seite oder Gruppe auf die Schaltfläche zum Hinzufügen einer Komponente. Wählen Sie **Overview** unter **Erweitert**.

![Die Overview-Kachel zeigt vier Quadrate und unten rechts eine Plus-Schaltfläche.](../../../assets/screenshots/components/overview/picker.nl.jpg)

## Kartenauswahl einstellen

Erstellen Sie das Karten-Template, bevor Sie es verknüpfen. Fügen Sie ein **Layout** hinzu, platzieren Sie darin einen **Header** und öffnen Sie bei beiden Komponenten den Reiter mit dem Zahnradsymbol. Weisen Sie unter **Tag** dem Layout **Link** und dem Header **Title** zu. Speichern Sie das Template. Jede Karte übernimmt Titel und Link der jeweiligen Unterseite.

1. Legen Sie die Unterseiten unter **Seiten** an. Verwenden Sie die Schaltfläche zum Anlegen einer Unterseite neben der übergeordneten Seite.
2. Beginnen Sie auf **Desktop**. Wählen Sie **Overview** und wählen Sie eine oder mehrere übergeordnete Seiten aus, deren Unterseiten angezeigt werden sollen.
3. Wählen Sie unter **TemplateId** das Template für die Karten. Stellen Sie dann die maximale Anzahl, die Karten pro Zeile, die Seitennavigation und den Abstand ein.
4. Wechseln Sie zu **Tablet** und **Mobilgerät**, um diese Einstellungen je Bildschirmgröße anzupassen. Die Auswahl der übergeordneten Seiten gilt für alle Geräte.
5. Aktivieren Sie die Seitennavigation, wenn Besucher durch mehrere Kartenseiten blättern sollen. Wählen Sie für den Abstand zwischen Karten eine Vorgabe oder geben Sie einen eigenen Wert ein.
6. Prüfen Sie Anordnung und Inhalt der Karten in der CMS-Vorschau auf Desktop und Smartphone. Im Bearbeitungsmodus können Sie die Unterseiten nicht über die Karten öffnen.
7. Öffnen Sie die Übersicht im Webshop, sobald die Übersichtsseite und ihre Unterseiten veröffentlicht sind. Klicken Sie auf die Karten und prüfen Sie, ob sie die richtigen Unterseiten öffnen.

Die Seite mit der Komponente **Overview** erscheint nicht als Karte in ihrer eigenen Übersicht.

![Die niederländischen Overview-Einstellungen auf Desktop zeigen die übergeordnete Seite, das Karten-Template, die Karten pro Zeile, die Seitennavigation und den Abstand.](../../../assets/screenshots/components/overview/settings-responsive.nl.jpg)

![Zwei Overview-Karten nebeneinander mit den Titeln Planten voor schaduw und Planten voor zon.](../../../assets/screenshots/components/overview/cards-preview.nl.jpg)

Das Karten-Template übernimmt für jede Karte den Titel aus den Einstellungen der jeweiligen Unterseite.

[Eine Seite erstellen und verwalten](../../pages/manage-pages.md) · [Ein Kartenbild anklickbar machen](../../editor/page-tags.md#ein-kartenbild-anklickbar-machen)

## Unterseiten überspringen

Wählen Sie **Overview** und öffnen Sie den Tab mit dem Zahnrad. Geben Sie unter **PageOffset** an, wie viele Unterseiten am Anfang übersprungen werden sollen. Mit **1** beginnt die Übersicht bei der zweiten Unterseite, mit **0** bei der ersten. Der Wert wird vor der Seitennavigation angewendet. Prüfen Sie in der CMS-Vorschau, welche Karte zuerst erscheint.

![Das Feld PageOffset im Tab mit dem Zahnrad.](../../../assets/screenshots/components/overview/page-offset.nl.jpg)
