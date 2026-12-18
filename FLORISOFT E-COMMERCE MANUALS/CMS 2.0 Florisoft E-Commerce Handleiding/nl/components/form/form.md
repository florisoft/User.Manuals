# Formulier

[Formulier](README.md) · [English](../../../en/components/form/form.md) · [Deutsch](../../../de/components/form/form.md) · [Français](../../../fr/components/form/form.md) · [Español](../../../es/components/form/form.md)

> [!IMPORTANT]
> Stel **Google reCAPTCHA** in voordat je het formulier publiceert. Zo help je de meeste automatische spam tegen te gaan. [Google reCAPTCHA aanmaken en inschakelen](#google-recaptcha-aanmaken-en-inschakelen)

Bouw een formulier met velden die passen bij je vraag. Vraag bijvoorbeeld om een onderwerp en een bericht bij een informatieverzoek.

## Waar vind je dit onderdeel?

Open de pagina in de CMS-editor. Klik in de **Navigator** rechts op **Component toevoegen** naast de pagina of groep. Zoek op **Formulier**. Zie [Onderdelen toevoegen en ordenen](../../editor/manage-components.md) als je die bediening nog niet kent.

![Componenttegel Form met het pictogram in het midden en de plusknop rechtsonder.](../../../assets/screenshots/components/form/picker.en.jpg)

De tegel **Form** (Formulier) in de Engelse componentkiezer. Klik rechtsonder op de **+** om het formulier toe te voegen.

## Zo gebruik je het onderdeel

1. Voeg **Formulier** toe aan de pagina.
2. Open het formulier en voeg de invoervelden toe die de kiezer daar aanbiedt.
3. Geef elk veld een begrijpelijke naam en controleer welke velden verplicht zijn.
4. Controleer in een testomgeving of de verzendknop werkt en of de bezoeker een bevestiging krijgt.

Staat het formulier rechtstreeks in een container, bijvoorbeeld direct onder de pagina? Kies dan bij **Formaat** uit **S**, **M** en **L**.

Voeg een tekstveld toe aan het formulier als de bezoeker een korte tekst moet invullen, bijvoorbeeld een onderwerp. Het veld staat daarna als **Tekst Input** onder **Formulier** in de Navigator.

![In de Navigator staat Tekst Input onder Formulier.](../../../assets/screenshots/components/form/text-input-navigator.nl.jpg)

## Google reCAPTCHA aanmaken en inschakelen

Zie je bij **Formulier** een waarschuwingspictogram in de **Navigator**? Wijs het pictogram aan om de melding te lezen. Controleer of **Gebruik Recaptcha** aanstaat voor het formulier en of reCAPTCHA in de webshopconfiguratie is ingesteld. Volg daarvoor de stappen hieronder.

![In de Navigator staat een waarschuwingsdriehoek naast Formulier.](../../../assets/screenshots/components/form/recaptcha-warning.nl.jpg)

Gebruik reCAPTCHA v3 om het formulier tegen automatische spam te beschermen. Google beoordeelt de verzending op de achtergrond met een score.

### 1. Maak de sleutels aan bij Google

1. Meld je aan met een Google-account dat het reCAPTCHA-project voor de webshop mag beheren. Open de [reCAPTCHA-registratie](https://www.google.com/recaptcha/admin/create).
2. Geef de registratie bij **Label** een herkenbare naam en kies **Score based (v3)**.
3. Voeg bij **Domains** de domeinnaam van de webshop toe, bijvoorbeeld `voorbeeld.nl`. Vul alleen de domeinnaam in, zonder protocol of paginapad.
4. Selecteer een Google Cloud-project en dien de registratie in. Als er nog geen project is, maak er dan eerst een aan. [Google Cloud-project aanmaken](https://console.cloud.google.com/projectcreate)
5. Noteer de **Site Key** en haal de **Secret Key** op. Beheer je de sleutel in Google Cloud, open dan **Integration** op de detailpagina van de sleutel en kies **Use legacy key**. [Google-documentatie over sleutels](https://docs.cloud.google.com/recaptcha/docs/create-key-website#find_legacy_key)

### 2. Stel reCAPTCHA in voor de webshop

Deze instellingen horen bij de configuratie van de webshop. Open de webshopinstellingen of vraag de webshopbeheerder om dit te doen.

| Webshopinstelling | Waarde |
| --- | --- |
| **RECAPTCHAACTIEF** | Ingeschakeld |
| **RECAPTCHASITEKEY** | De **Site Key** van Google |
| **RECAPTCHASECRETKEY** | De **Secret Key** van dezelfde registratie |

Sla de instellingen op en laat de webshop opnieuw starten. Bewaar de **Secret Key** in de beveiligde webshopinstellingen. Deel hem niet via chat of schermafbeeldingen.

### 3. Zet reCAPTCHA aan voor het formulier

1. Selecteer **Formulier** in de **Navigator** en schakel **Gebruik Recaptcha** in. Is de optie uitgeschakeld, controleer dan of reCAPTCHA actief is in de webshopinstellingen en beide sleutels zijn ingevuld.
2. Sla de pagina op en publiceer de wijziging in de testomgeving. [Opslaan en publiceren](../../pages/save-publish.md)
3. Open de formulierpagina in de testwebshop op het geregistreerde domein. Verstuur het formulier met testgegevens en controleer de bevestiging. Kijk daarna in de formulierregistratie van het CMS of de verzending is vastgelegd. [Formulierregistratie](../../settings/form-tracking.md)

## Voorbeeld

![Bij E-mail subject staat het onderwerp voor het oefenformulier. De preview toont het veld Waar kunnen we mee helpen?](../../../assets/screenshots/components/form/example.en.png)

1. Bij **E-mail subject** staat het onderwerp voor het oefenformulier.
2. De preview toont het veld **Waar kunnen we mee helpen?**.
