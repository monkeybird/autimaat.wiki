**!wieis `<gebruiker>`**

    <gebruiker>: [optioneel] Volledge, of gedeeltelijke naam of hostmask van de gebruiker in kwestie.

Geeft een overzicht van het hostmask en alle nicknames die bij de bot bekend zijn voor een specifieke gebruiker.


**!firston `<gebruiker>`**

    <gebruiker>: [optioneel] Volledge, of gedeeltelijke naam of hostmask van de gebruiker in kwestie.

Geeft aan wanneer een bepaalde gebruiker voor het eerst in het kanaal gezien werd.


**!laston `<gebruiker>`**

    <gebruiker>: [optioneel] Volledge, of gedeeltelijke naam of hostmask van de gebruiker in kwestie.

Geeft aan wanneer een bepaalde gebruiker voor het laatst in het kanaal gezien werd.


## Tracking

Deze plugin heeft, naast bovenstaande commandos, ook een passieve functie. Bij elk bericht dat binnen komt van een gebruiker, registreerd deze plugin het tijdstip voor het bericht. Indie de gebruiker nog niet bekend is, wordt deze automatisch toegevoegd aan de lijst van bekende gebruikers. Deze gegevens worden periodiek opgeslagen in een extern bestand en worden gebruikt om onderstaande commandos te laten functioneren. De inhoud van de berichten worden niet opgeslagen door deze plugin.


## Mibbit

De plugin herkent mibbit gebruikers en slaat deze op onder hun eigen IP adres, i.p.v. het mibbit adres. De reden is dat dezelfde gebruiker, via mibbit, soms meerdere hostmasks kan hebben. Aangezien deze plugin een gebruiker identificeert op basis van het hostmask, heeft een mibbit gebruiker een extra stapje werk nodig om dit voor elkaar te krijgen. Bijvoorbeeld, de volgende twee hostmasks vertegenwoordigen dezelfde gebruiker:

    12abcdef@irc1.mibbit.com
    12abcdef@irc2.mibbit.com

De plugin haalt alles achter het `@` teken weg en gebruikt alleen `12abcdef` als identificatie voor de gebruiker. Indien nodig, kan deze waarde omgezet worden naar het IPv4 adres van de gebruiker. De gebruiker zal bij de bot bekend staan onder hostmask `12abcdef`.
