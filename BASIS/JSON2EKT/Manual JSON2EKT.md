<img src="../../fslogo.png">

# Florisoft Manual JSON2EKT - EKT messages during an email outage

If a Microsoft 365 outage prevents you from receiving EKT messages by email, you can retrieve auction purchases directly from Royal FloraHolland. Florisoft JSON2EKT converts the JSON file into EKT files that can be processed in Florisoft via the timer machine.

**Please note: the screenshots in this manual may differ slightly from what you see on your screen.**

## Table of contents

[Download the JSON file from Royal FloraHolland](#download-the-json-file-from-royal-floraholland)  
[Download and install JSON2EKT](#download-and-install-json2ekt)  
[Generate EKT files](#generate-ekt-files)  
[Import EKT files into Florisoft](#import-ekt-files-into-florisoft)  
[After the email outage has been resolved](#after-the-email-outage-has-been-resolved)  

## Download the JSON file from Royal FloraHolland

|Step|Explanation|
|:-:|:--|
|**1**|Log in to *My Royal FloraHolland*. Go to *Marktplaats* (Marketplace) and click **EKT Online**.<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image1.png"></details>|
|**2**|Select the date, **Tijd vanaf** (start time) and **Tijd tot** (end time) for the missing purchases. Click **ZOEK** (Search).<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image2.png"></details>|
|**3**|Check that the required transactions are displayed.<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image3.png"></details>|
|**4**|Click the download button (down arrow) in the top right. The JSON file is saved in your browser's download folder. Use the original file for processing.<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image4.png"></details>|

**Please note:** the JSON file contains sensitive purchase data. Do not share it unnecessarily.

## Download and install JSON2EKT

|Step|Explanation|
|:-:|:--|
|**1**|Download [FlorisoftJson2Ekt-Setup-1.0.1.exe](https://github.com/florisoft/Json2Ekt/releases/download/v1.0.1/FlorisoftJson2Ekt-Setup-1.0.1.exe). If you cannot access the download, request the installer from Florisoft Support.|
|**2**|Open the installer. If desired, select **Snelkoppeling op het bureaublad** (desktop shortcut), click **Volgende** (Next) and complete installation.<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image5.png"></details>|
|**3**|Open Florisoft JSON2EKT using the shortcut.<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image6.png"></details>|

## Generate EKT files

|Step|Explanation|
|:-:|:--|
|**1**|Click *Bladeren...* (Browse) next to **JSON-bestand** and select the downloaded JSON file. Click *Bladeren...* next to **Uitvoermap** (output folder) and preferably select a separate, empty folder. Click **Inlezen** (Read).<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image7.png"></details>|
|**2**|Check the counts under **Aankopen** (purchases), **Klaar voor EKT** (ready) and **Niet om te zetten** (cannot convert). Check **Problemen** (problems) if purchases cannot be converted. Contact Florisoft Support if necessary.|
|**3**|Click **Genereer EKT-bestanden** (Generate EKT files). Check the confirmation for the number of files written. Click **Sluiten** (Close), then **Map openen** (Open folder).<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image8.png"></details>|

## Import EKT files into Florisoft

|Step|Explanation|
|:-:|:--|
|**1**|Copy the regular TXT files from the output folder to the correct **IN folder** on the timer machine. The path `C:\NET440\USER\IN` shown in the screenshots is only an example. Contact Florisoft Support if you do not know the correct location.<details><summary><b>Click here for an example image</b></summary><img src=".JSON2EKT/media/image9.png"></details>|
|**2**|Keep the **klokvoorverkoop** subfolder separate. Only import these files separately if required (see warning below).|
|**3**|Check in Florisoft that the missing purchases have been processed.|

### Please note: clock presales

Clock presale purchases with an AAJ reference are automatically saved in the separate `klokvoorverkoop` subfolder and imported separately. If these purchases have already been processed via the **ETrade07 connection**, do not import these EKT files again. Doing so creates unwanted new stock parcels. Do not copy these files into the IN folder without checking whether they are required. Contact Florisoft Support if in doubt.

## After the email outage has been resolved

|Step|Explanation|
|:-:|:--|
|**1**|The original EKT messages may still arrive by email. When **NODUBCHECK** is configured and used correctly, duplicate processing is prevented. Contact Florisoft Support if you are unsure about the configuration.|
