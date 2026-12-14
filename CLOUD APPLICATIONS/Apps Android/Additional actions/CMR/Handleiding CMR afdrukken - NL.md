![Florisoft logo](https://raw.githubusercontent.com/florisoft/User.Manuals/main/fslogo.png)

# CMR-printer en wachtrij instellen

Deze instructies gelden voor Final Outbound Check en Trolley Loading. De melding **ingepland** betekent dat de opdracht in de wachtrij staat. De timer verwerkt de opdracht daarna.

U kiest de printer in de Backoffice. De wachtrij heeft geen eigen printerkoppeling. De timer gebruikt de opgeslagen CMR-afdrukinstellingen van de Florisoft-gebruiker waaronder hij draait.

## Printer instellen en testen

1. Controleer in **Constanten → Timer** op welke werkplek en met welke gebruiker **Uitvoeren Queue** draait. Controleer of dit proces actief is en regelmatig wordt uitgevoerd. Laat een bestaande wachtrij op de huidige werkplek draaien.
2. Controleer op die werkplek of de CMR-printer beschikbaar is voor het Windows-account van de timer. Druk een Windows-testpagina af.
3. Meld u in de Backoffice aan als dezelfde Florisoft-gebruiker die de wachtrij verwerkt. Selecteer in de facturenbak een testorder en kies **CMR printen**.
4. Kies in de afdrukinstellingen de CMR-lay-out, kies **Printer** als bestemming en selecteer de gewenste printer. Sla de instellingen op en druk de testorder af. Open de afdrukinstellingen opnieuw en controleer of de keuzes bewaard zijn.
5. Kies in de app een **andere testorder** waarvoor nog geen CMR is ingepland of geprint. Vraag één afdruk aan. Wacht tot de timer de wachtrij heeft verwerkt en controleer of de juiste CMR uit de gekozen printer komt.

## Wel ingepland, geen papier?

Noteer debiteur, ordernummer en tijdstip. Controleer eerst of **Uitvoeren Queue** sinds de aanvraag heeft gedraaid. Laat de beheerder in het logboek van de wachtrij de opdracht **CMRPrint** opzoeken. Controleer bij een fout de order en de beschikbaarheid van de lay-out. Bij een geslaagde verwerking controleert u de Windows-afdrukwachtrij op de timerwerkplek. Controleer bij problemen met één klant ook de afwijkende CMR-lay-out en printer bij die debiteur. Vraag geen tweede afdruk aan zolang de eerste opdracht nog wacht.
