**!reminder `<tijd>`**<br />
**!reminder `<tijd> <bericht>`**

    <tijd>: De tijd waarop de reminder gegeven moet worden. Dit kan een absolute tijd zijn in het formaat "HH:MM", of een aantal minuten vanaf het huidige tijdstip.
    <bericht>: [Optioneel] Dit is een optioneel bericht wat bij de reminder vermeld moet worden.

Dit commando laat de gebruiker een reminder instellen voor een specifiek tijdstip, of X minuten in de toekomst.
Dit kan optioneel met een eigen bericht wat er bij vermeld moet worden. De bot zal op het gewenste tijdstip een bericht sturen naar de gebruiker die de reminder heeft ingesteld. Bij het instellen van een reminder, krijgt de gebruiker een uniek ID voor het alarm. Dit ID kan gebruikt worden om het alarm weer te verwijderen.

```
20:30 <karel> !reminder 10 Thee is klaar
20:30 <bot> karel, het alarm is ingesteld. Je kunt het verwijderen met: !reminder_remove **4wfp4**
...
20:40 <bot> karel, het is 20:40: Thee is klaar
```


```
14:13 <karel> !reminder 17:30 Tijd voor avondeten.
14:13 <bot> karel, het alarm is ingesteld. Je kunt het verwijderen met: !reminder_remove **2x8f0**
...
17:30 <bot> karel, het is 17:30: Tijd voor avondeten.
```

**!reminder_remove `<id>`**

    <id>: Het unieke alarm ID dat verkregen is bij het instellen.

Dit commando verwijdert de reminder. Dit kan alleen gedaan worden door de gebruiker die het heeft ingesteld.


```
20:30 <karel> !reminder 10 Thee is klaar
20:30 <bot> karel, het alarm is ingesteld. Je kunt het verwijderen met: !reminder_remove **cce7u**
20:30 <karel> !reminder_remove cce7u
20:30 <bot> karel, het alarm is verwijderd.
```