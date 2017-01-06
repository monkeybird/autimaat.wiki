**!help**

Dit commando geeft de gebruiker de link naar deze wiki.


**!versie**

Geeft versie informatie van de bot weer, samen met een link naar de broncode.


[X] **!nick `<nickname>`**<br />
[X] **!nick `<nickname> <nickserv wachtwoord>`**<br />

    <nickname>: De nieuwe naam voor de bot.
    <nickserv wachtwoord>: [Optioneel] Het Nickserv wachtwoord waarmee de bot zich dient aan te melden voor het gebruik van de nieuwe naam.

Dit command stelt een beheerder in staat om de bot een nieuwe nickname te geven. Deze wijziging word opgeslagen in het bot profiel document en blijft dus van kracht tot de naam weer expliciet gewijzigd wordt.


[X] **!log**<br />
[X] **!log `<status>`**

    <status>: [optioneel] Een waarde die aangeeft of logging aan- of uit-geschakeld moet worden: ja/nee, j/n, aan/uit, a/u, 1/0

Schakelt het loggen van inkomende data aan of uit, of geeft de huidige logstatus weer. Dit betekent dat chat data wordt opgeslagen in logbestand. De reden voor deze functionaliteit is twee-voudig:

1. Het maakt het gemakkelijker om programmeer-fouten in de bot op te sporen en te repareren.
2. Kanaal admins zijn niet 24 uur per dag online, en kunnen daarom belangrijke informatie missen. Als er zich een conflict heeft voorgedaan tussen gebruikers, is het belangrijk dat de admins een accuraat beeld heeft van wat er wel en niet is gezegd. De log bestanden die de bot bijhoudt, kunnen uitsluitend door de admins geraadpleegd worden om zodoende tot een juiste reactie op de situatie te komen.

Log bestanden worden niet langer dan 2 weken bewaard. Na deze tijd, worden ze automatisch door de bot verwijderd.


[X] **!join `<kanaal>`**<br />
[X] **!join `<kanaal> <wachtwoord>`**<br />
[X] **!join `<kanaal> <wachtwoord> <sleutel>`**

    <kanaal>: Naam van het te betreden kanaal.
    <wachtwoord>: [optioneel] Chanserv wachtwoord voor de bot in dit kanaal.
    <sleutel>: [optioneel] Toegangssleutel (key) voor het kanaal.

Instrueer de bot om het opgegeven kanaal te betreden.


[X] **!part `<kanaal>`**

    <kanaal>: Naam van het te verlaten kanaal.

Instrueer de bot het opgegeven kanaal te verlaten.


[X] **!bazen**

Geeft een lijst weer met alle bekende bot beheerders. Dit betreft de hostmasks die in de 'whitelist' van de bot vermeld staan.


[X] **!baas `<hostmask>`**

    <hostmask>: Hostmask van de gebruiker in kwestie.

Geeft een bepaalde gebruiker beheerderstoegang tot de bot. Deze toegang is permanent, of tot de gebruiker expliciet de toegang weer ontzegt wordt d.m.v. **!ontbaas**.


[X] **!ontbaas `<hostmask>`**

    <hostmask>: Hostmask van de gebruiker in kwestie.

Ontneemt een bepaalde gebruiker beheerderstoegang tot de bot. Deze actie is permanent, of totdat de gebruiker weer expliciet wordt toegevoegd d.m.v. **!baas**.


[X] **!herstart**

Instrueer de bot zichzelf te herstarten. Deze actie wordt onmiddelijk uitgevoerd. Gedurende de herstart blijft de bot wel online en bruikbaar. Een volledige herstart duurt doorgaans hooguit enkele seconden.

De functie van dit commando is om een herstart te forceren, mochten er technische problemen zijn, of men wil de configuratie bestanden opnieuw inladen, nadat deze handmatig door iemand zijn gewijzigd.

Houdt er rekening mee dat, in dit laatste geval, de bot niet automatisch een nieuw kanaal zal bezoeken, mocht dit aan de configuratie toegevoegd zijn. Bij een herstart middels dit commando, neemt de bot de volledige netwerk-status van het oude bot-process over. Inclusief de kanalen waar de bot in zit. De bot zal dus handmatig het nieuwe kanaal ingestuurd moeten worden, d.m.v. het **!join** commando.

[X] **!n00p**<br />
[X] **!n00p `<kanaal>`**

    <kanaal>: [optioneel] Het kanaal waar de bot operator status heeft.

Instrueer de bot zichzelf operator status te ontnemen. Wanneer dit commando in een ander kanaal of in PM wordt gegeven, moet de naam van het kanaal worden meegegeven. Het kan een paar seconden duren voordat de statuswijziging door de IRC servers is doorgevoerd.