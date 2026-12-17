<img src="../../fslogo.png">

# Florisoft Handleiding JSON2EKT - EKT-berichten bij een e-mailstoring

Wanneer u door een storing bij Microsoft 365 geen EKT-berichten per e-mail ontvangt, kunt u klokaankopen rechtstreeks ophalen bij Royal FloraHolland. Met Florisoft JSON2EKT zet u het JSON-bestand om naar EKT-bestanden die via de timermachine in Florisoft verwerkt kunnen worden.

**Let op: afbeeldingen in deze handleiding kunnen enigszins afwijken van hetgeen u op uw scherm te zien krijgt.**

## Inhoudsopgave

[JSON-bestand downloaden vanuit Royal FloraHolland](#json-bestand-downloaden-vanuit-royal-floraholland)  
[JSON2EKT downloaden en installeren](#json2ekt-downloaden-en-installeren)  
[EKT-bestanden genereren](#ekt-bestanden-genereren)  
[EKT-bestanden inlezen in Florisoft](#ekt-bestanden-inlezen-in-florisoft)  
[Na herstel van de e-mailstoring](#na-herstel-van-de-e-mailstoring)  

## JSON-bestand downloaden vanuit Royal FloraHolland

|Stap|Uitleg|
|:-:|:--|
|**1**|Log in op *Mijn Royal FloraHolland*. Ga naar *Marktplaats* en klik op **EKT Online**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image1.png"></details>|
|**2**|Selecteer de datum, **Tijd vanaf** en **Tijd tot** voor de ontbrekende aankopen. Klik op **ZOEK**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image2.png"></details>|
|**3**|Controleer of de gewenste transacties worden getoond.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image3.png"></details>|
|**4**|Klik rechtsboven op de downloadknop (pijl omlaag). Het JSON-bestand wordt opgeslagen in de downloadmap van uw browser. Gebruik het originele bestand voor de verwerking.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image4.png"></details>|

**Let op:** het JSON-bestand bevat gevoelige aankoopgegevens. Deel het niet onnodig.

## JSON2EKT downloaden en installeren

|Stap|Uitleg|
|:-:|:--|
|**1**|Download [FlorisoftJson2Ekt-Setup-1.0.1.exe](https://github.com/florisoft/Json2Ekt/releases/download/v1.0.1/FlorisoftJson2Ekt-Setup-1.0.1.exe). Heeft u geen toegang tot deze download? Vraag het installatiebestand op bij Florisoft Support.|
|**2**|Open het installatiebestand. Vink desgewenst **Snelkoppeling op het bureaublad** aan, klik op **Volgende** en rond de installatie af.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image5.png"></details>|
|**3**|Open Florisoft JSON2EKT via de snelkoppeling.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image6.png"></details>|

## EKT-bestanden genereren

|Stap|Uitleg|
|:-:|:--|
|**1**|Klik bij **JSON-bestand** op *Bladeren...* en selecteer het eerder gedownloade JSON-bestand. Klik bij **Uitvoermap** op *Bladeren...* en selecteer bij voorkeur een aparte, lege map. Klik vervolgens op **Inlezen**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image7.png"></details>|
|**2**|Controleer de aantallen bij **Aankopen**, **Klaar voor EKT** en **Niet om te zetten**. Controleer het tabblad **Problemen** indien aankopen niet omgezet kunnen worden. Neem zo nodig contact op met Florisoft Support.|
|**3**|Klik op **Genereer EKT-bestanden**. Controleer in de melding hoeveel bestanden zijn geschreven. Klik op **Sluiten** en daarna op **Map openen**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image8.png"></details>|

## EKT-bestanden inlezen in Florisoft

|Stap|Uitleg|
|:-:|:--|
|**1**|Kopieer de reguliere TXT-bestanden vanuit de uitvoermap naar de juiste **IN-map** op de timermachine. Het pad `C:\NET440\USER\IN` in de afbeeldingen is slechts een voorbeeld. Weet u niet waar de map staat? Neem contact op met Florisoft Support.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img src=".JSON2EKT/media/image9.png"></details>|
|**2**|Laat de submap **klokvoorverkoop** apart staan. Lees deze alleen afzonderlijk in indien dit nodig is (zie de waarschuwing hieronder).|
|**3**|Controleer in Florisoft of de ontbrekende aankopen zijn verwerkt.|

### Let op: klokvoorverkoop

Klokvoorverkoopaankopen met een AAJ-referentie worden automatisch in de aparte submap `klokvoorverkoop` opgeslagen en worden afzonderlijk ingelezen. Wanneer deze aankopen al via de **ETrade07-koppeling** zijn verwerkt, hoeft u deze EKT-bestanden niet opnieuw in te lezen. Het alsnog inlezen maakt nieuwe, ongewenste partijen in de voorraad aan. Kopieer de bestanden uit deze submap daarom niet zonder meer naar de IN-map. Neem bij twijfel contact op met Florisoft Support.

## Na herstel van de e-mailstoring

|Stap|Uitleg|
|:-:|:--|
|**1**|De oorspronkelijke EKT-berichten kunnen alsnog per e-mail binnenkomen. Wanneer **NODUBCHECK** correct is ingesteld en wordt gebruikt, wordt dubbele verwerking voorkomen. Neem bij twijfel over de inrichting contact op met Florisoft Support.|
