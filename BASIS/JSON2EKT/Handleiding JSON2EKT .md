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
|**1**|Log in op *Mijn Royal FloraHolland*. Ga naar *Marktplaats* en klik op **EKT Online**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img width="960" height="580" alt="image1" src="https://github.com/user-attachments/assets/4da8bb95-4817-4121-97d8-1e3728a1bee1" />></details>|
|**2**|Selecteer de datum, **Tijd vanaf** en **Tijd tot** voor de ontbrekende aankopen. Klik op **ZOEK**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><<img width="1696" height="1024" alt="image2" src="https://github.com/user-attachments/assets/1984602b-fc4b-4da0-a851-ee8f59649108" />"></details>|
|**3**|Controleer of de gewenste transacties worden getoond.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><<img width="1696" height="1024" alt="image3" src="https://github.com/user-attachments/assets/a8152e92-19a9-4fae-967d-2ea380b6a8b8" />></details>|
|**4**|Klik rechtsboven op de downloadknop (pijl omlaag). Het JSON-bestand wordt opgeslagen in de downloadmap van uw browser. Gebruik het originele bestand voor de verwerking.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><<img width="1696" height="1024" alt="image4" src="https://github.com/user-attachments/assets/ac57c741-dd4f-4130-99ae-7c2c70e7ccb5" />"></details>|

**Let op:** het JSON-bestand bevat gevoelige aankoopgegevens. Deel het niet onnodig.

## JSON2EKT downloaden en installeren

|Stap|Uitleg|
|:-:|:--|
|**1**|Download [FlorisoftJson2Ekt-Setup-1.0.1.exe](https://github.com/florisoft/Json2Ekt/releases/download/v1.0.1/FlorisoftJson2Ekt-Setup-1.0.1.exe). Heeft u geen toegang tot deze download? Vraag het installatiebestand op bij Florisoft Support.|
|**2**|Open het installatiebestand. Vink desgewenst **Snelkoppeling op het bureaublad** aan, klik op **Volgende** en rond de installatie af.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><<img width="598" height="464" alt="image5" src="https://github.com/user-attachments/assets/210443e9-bdd4-426f-ad1d-1b792e48550a" />"></details>|
|**3**|Open Florisoft JSON2EKT via de snelkoppeling.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img width="1182" height="812" alt="image6" src="https://github.com/user-attachments/assets/9cdbf7ea-daa5-4a14-ac21-d7e4d8d1bbbb" />></details>|

## EKT-bestanden genereren

|Stap|Uitleg|
|:-:|:--|
|**1**|Klik bij **JSON-bestand** op *Bladeren...* en selecteer het eerder gedownloade JSON-bestand. Klik bij **Uitvoermap** op *Bladeren...* en selecteer bij voorkeur een aparte, lege map. Klik vervolgens op **Inlezen**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><img width="1182" height="812" alt="image7" src="https://github.com/user-attachments/assets/bd378afd-b293-4b11-aebc-677e6ae95ded" />></details>|
|**2**|Controleer de aantallen bij **Aankopen**, **Klaar voor EKT** en **Niet om te zetten**. Controleer het tabblad **Problemen** indien aankopen niet omgezet kunnen worden. Neem zo nodig contact op met Florisoft Support.|
|**3**|Klik op **Genereer EKT-bestanden**. Controleer in de melding hoeveel bestanden zijn geschreven. Klik op **Sluiten** en daarna op **Map openen**.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><<img width="1182" height="812" alt="image8" src="https://github.com/user-attachments/assets/4ba02a2a-ef57-4ad8-ba78-56989c18ad45" />></details>|

## EKT-bestanden inlezen in Florisoft

|Stap|Uitleg|
|:-:|:--|
|**1**|Kopieer de reguliere TXT-bestanden vanuit de uitvoermap naar de juiste **IN-map** op de timermachine. Het pad `C:\NET440\USER\IN` in de afbeeldingen is slechts een voorbeeld. Weet u niet waar de map staat? Neem contact op met Florisoft Support.<details><summary><b>Klik hier voor uw voorbeeld afbeelding</b></summary><<img width="1898" height="1038" alt="image9" src="https://github.com/user-attachments/assets/4840afd1-0508-4210-8bc0-05a4489d516f" />"></details>|
|**2**|Laat de submap **klokvoorverkoop** apart staan. Lees deze alleen afzonderlijk in indien dit nodig is (zie de waarschuwing hieronder).|
|**3**|Controleer in Florisoft of de ontbrekende aankopen zijn verwerkt.|

### Let op: klokvoorverkoop

Klokvoorverkoopaankopen met een AAJ-referentie worden automatisch in de aparte submap `klokvoorverkoop` opgeslagen en worden afzonderlijk ingelezen. Wanneer deze aankopen al via de **ETrade07-koppeling** zijn verwerkt, hoeft u deze EKT-bestanden niet opnieuw in te lezen. Het alsnog inlezen maakt nieuwe, ongewenste partijen in de voorraad aan. Kopieer de bestanden uit deze submap daarom niet zonder meer naar de IN-map. Neem bij twijfel contact op met Florisoft Support.

## Na herstel van de e-mailstoring

|Stap|Uitleg|
|:-:|:--|
|**1**|De oorspronkelijke EKT-berichten kunnen alsnog per e-mail binnenkomen. Wanneer **NODUBCHECK** correct is ingesteld en wordt gebruikt, wordt dubbele verwerking voorkomen. Neem bij twijfel over de inrichting contact op met Florisoft Support.|
