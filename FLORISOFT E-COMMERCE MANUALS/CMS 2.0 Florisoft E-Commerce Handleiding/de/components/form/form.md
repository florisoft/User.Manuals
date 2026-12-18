# Form

[Bilden](README.md) · [Nederlands](../../../nl/components/form/form.md) · [English](../../../en/components/form/form.md) · [Français](../../../fr/components/form/form.md) · [Español](../../../es/components/form/form.md)

> [!IMPORTANT]
> Richten Sie **Google reCAPTCHA** ein, bevor Sie das Formular veröffentlichen. So können Sie einen Großteil des automatisierten Spams abwehren. [Google reCAPTCHA erstellen und aktivieren](#google-recaptcha-erstellen-und-aktivieren)

Die Komponente **Form** heißt in der deutschen Komponentenauswahl **Bilden**.

Erstellen Sie ein Formular mit Feldern für Ihren Anwendungsfall. Für eine allgemeine Anfrage können Sie zum Beispiel nach einem Betreff und einer Nachricht fragen.

## Komponente finden

Öffnen Sie die Seite im CMS-Editor. Klicken Sie rechts im **Navigator** auf die Schaltfläche zum Hinzufügen einer Komponente neben der Seite oder Gruppe. Suchen Sie **Bilden** und klicken Sie unten rechts auf der Kachel auf **+**. [Komponenten hinzufügen und anordnen](../../editor/manage-components.md)

![Form-Kachel in der Komponentenauswahl mit Symbol in der Mitte und Plus-Schaltfläche unten rechts.](../../../assets/screenshots/components/form/picker.en.jpg)

## Formular einrichten

1. Fügen Sie der Seite **Form** hinzu.
2. Öffnen Sie das Formular und fügen Sie die benötigten Felder aus seiner Komponentenauswahl hinzu.
3. Geben Sie jedem Feld eine eindeutige Beschriftung und prüfen Sie, welche Felder Pflichtfelder sind.
4. Prüfen Sie in einer Testumgebung, ob sich das Formular absenden lässt und der Besucher eine Bestätigung erhält.

Wenn das Formular direkt in einem Container steht, zum Beispiel direkt unter der Seite, wählen Sie unter **Größe** zwischen **S**, **M** und **L**.

Fügen Sie ein Textfeld hinzu, wenn Besucher einen kurzen Text wie einen Betreff eingeben sollen. Das Feld erscheint danach als **Texteingabe** unter **Form** im Navigator.

![Im niederländischen Navigator steht Tekst Input unter Formulier.](../../../assets/screenshots/components/form/text-input-navigator.nl.jpg)

## Google reCAPTCHA erstellen und aktivieren

Wenn bei **Form** im **Navigator** ein Warnsymbol erscheint, bewegen Sie den Mauszeiger darauf, um die Meldung zu lesen. Prüfen Sie, ob reCAPTCHA im Formular aktiviert und für den Webshop konfiguriert ist. Folgen Sie dazu den Schritten unten.

Mit reCAPTCHA v3 schützen Sie das Formular vor automatisiertem Spam. Google bewertet die Übermittlung im Hintergrund und weist ihr einen Punktwert zu.

![Im niederländischen Navigator steht ein Warndreieck neben Formulier.](../../../assets/screenshots/components/form/recaptcha-warning.nl.jpg)

### 1. Schlüssel bei Google erstellen

1. Melden Sie sich mit einem Google-Konto an, das das reCAPTCHA-Projekt des Webshops verwalten darf. Öffnen Sie die [reCAPTCHA-Registrierung](https://www.google.com/recaptcha/admin/create).
2. Geben Sie unter **Label** einen leicht erkennbaren Namen ein und wählen Sie **Score based (v3)**.
3. Tragen Sie unter **Domains** die Domain des Webshops ein, etwa `example.com`. Geben Sie die Domain ohne Protokoll und Seitenpfad ein.
4. Wählen Sie ein Google-Cloud-Projekt und senden Sie die Registrierung ab. Falls noch kein Projekt vorhanden ist, legen Sie zuerst eines an. [Ein Google-Cloud-Projekt erstellen](https://console.cloud.google.com/projectcreate)
5. Notieren Sie den **Site Key** und rufen Sie den **Secret Key** ab. Wenn Sie den Schlüssel in Google Cloud verwalten, öffnen Sie in seinen Details **Integration** und wählen Sie **Use legacy key**. [Google-Anleitung zu reCAPTCHA-Schlüsseln](https://docs.cloud.google.com/recaptcha/docs/create-key-website#find_legacy_key)

### 2. reCAPTCHA für den Webshop konfigurieren

Diese Einstellungen gehören zur Webshop-Konfiguration. Öffnen Sie die Webshop-Einstellungen oder bitten Sie Ihren Webshop-Administrator, sie zu konfigurieren.

| Webshop-Einstellung | Wert |
| --- | --- |
| **RECAPTCHAACTIEF** | Aktiviert |
| **RECAPTCHASITEKEY** | Der **Site Key** von Google |
| **RECAPTCHASECRETKEY** | Der **Secret Key** aus derselben Registrierung |

Speichern Sie die Einstellungen und lassen Sie den Webshop neu starten. Bewahren Sie den **Secret Key** in den geschützten Webshop-Einstellungen auf. Halten Sie ihn aus Chats und Screenshots heraus.

### 3. reCAPTCHA für das Formular aktivieren

1. Wählen Sie **Form** im **Navigator** und aktivieren Sie **Recaptcha verwenden**. Falls die Option deaktiviert ist, prüfen Sie, ob reCAPTCHA in den Webshop-Einstellungen aktiv ist und beide Schlüssel eingetragen sind.
2. Speichern Sie die Seite und veröffentlichen Sie die Änderung in der Testumgebung. [Speichern und veröffentlichen](../../pages/save-publish.md)
3. Öffnen Sie die Formularseite im Test-Webshop unter der registrierten Domain. Senden Sie das Formular mit Testdaten ab und prüfen Sie die Bestätigung. Sehen Sie danach in der Formularverfolgung des CMS nach, ob die Übermittlung erfasst wurde. [Formularereignisse prüfen](../../settings/form-tracking.md)

## Beispiel

![E-mail subject legt den Betreff für das Übungsformular fest. Die Vorschau zeigt das Feld Waar kunnen we mee helpen?.](../../../assets/screenshots/components/form/example.en.png)
