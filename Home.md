## Overzicht van ondersteunde commandos

Hier volgt een overzicht van alle ondersteunde bot commandos.
Commandos die gemarkeerd zijn met __[X]__ zijn beschermd en kunnen uitsluitend uitgevoerd worden door bot beheerders. 

Dit document is geschreven voor bot versie **1.13**.

----
**website/youtube titels**

Dit is geen commando wat door een gebruiker uitgevoerd kan worden, maar is een passieve activiteit die de bot automatisch uitvoert.

De bot scanned alle berichten die in een kanaal of PM gepost worden en zoekt naar geldige URLs. De bot zal hierop reageren met de titel van de pagina waar de link naar verwijst. Dit onder voorbehoud dat de pagina een (X)HTML document is en ergens in de eerste 16 kilobytes een `<title></title>` tag bevat. Bijvoorbeeld:

    <gekkehenkie> Je kunt even op het forum kijken: http://www.autsider.net/forum/
    <bot> De link van gekkehenkie toont: AutSider Forum - Forumoverzicht

Voor links naar youtube videos geld hetzelfde verhaal, maar hier geeft de bot, indien mogelijk, ook de speelduur van de video aan. Bijvoorbeeld:

    <gekkehenkie> Dit is het beste plaatje in het universum: https://www.youtube.com/watch?v=dQw4w9WgXcQ
    <bot> De link van gekkehenkie toont: Rick Astley - Never Gonna Give You Up - YouTube (speelduur: 3m33s)

----
**!help**

Dit commando geeft de gebruiker de link naar deze wiki.


**!versie**

Geeft versie informatie van de bot weer, samen met een link naar de broncode.


**!watis `<term>`**

    <term>: De term waarvoor de definitie gevraagd word.

Geeft de definitie van de opgegeven term.


**!definities**

Geeft de gebruiker, in een PM venster, een lijst van alle bekende definities.


**!weer `<lokatie>`**

    <lokatie>: Naam van de lokatie in kwestie. Dit is een dorp of stad, optioneel gevolgd door een land code. Bijv.: "amsterdam" of "amsterdam,NL"

Toont het huidige weer voor een specifieke lokatie.


**!weerfc `<lokatie>`**

    <lokatie>: Naam van de lokatie in kwestie. Dit is een dorp of stad, optioneel gevolgd door een land code. Bijv.: "amsterdam" of "amsterdam,NL"

Toont een 3-daagse weersvoorspelling voor een specifieke lokatie. Deze informatie wordt naar een PM venster gestuurd, omdat het de chat te onrustig maakt en over kan komen als spam.


**!wieis `<gebruiker>`**

    <gebruiker>: [optioneel] Volledge, of gedeeltelijke naam of hostmask van de gebruiker in kwestie.

Geeft een overzicht van het hostmask en alle nicknames die bij de bot bekend zijn voor een specifieke gebruiker.


**!firston `<gebruiker>`**

    <gebruiker>: [optioneel] Volledge, of gedeeltelijke naam of hostmask van de gebruiker in kwestie.

Geeft aan wanneer een bepaalde gebruiker voor het eerst in het kanaal gezien werd.


**!laston `<gebruiker>`**

    <gebruiker>: [optioneel] Volledge, of gedeeltelijke naam of hostmask van de gebruiker in kwestie.

Geeft aan wanneer een bepaalde gebruiker voor het laatst in het kanaal gezien werd.


**!aai `<wie>`**<br />
**!knuffel `<wie>`**<br />
**!peuk `<wie>`**<br />
**!bier `<wie>`**<br />
**!wijn `<wie>`**<br />
**!port `<wie>`**<br />
**!whiskey `<wie>`**<br />
**!fris `<wie>`**<br />
**!koffie `<wie>`**<br />
**!thee `<wie>`**<br />

    <wie>: [optioneel] Naam van de ontvanger.

Geef jezelf of iemand anders het aangegeven item.

[X] **!log**<br />
[X] **!log `<status>`**

    <status>: [optioneel] Een waarde die aangeeft of logging aan- of uit-geschakeld moet worden: ja/nee, j/n, aan/uit, a/u, 1/0

Schakelt het loggen van inkomende data aan of uit, of geeft de huidige logstatus weer. Dit betekent dat chat data wordt opgeslagen in logbestand. De reden voor deze functionaliteit is twee-voudig:

1. Het maakt het gemakkelijker om programmeer-fouten in de bot op te sporen en te repareren.
2. Kanaal admins zijn niet 24 uur per dag online, en kunnen daarom belangrijke informatie missen. Als er zich een conflict heeft voorgedaan tussen gebruikers, is het belangrijk dat de admins een accuraat beeld heeft van wat er wel en niet is gezegd. De log bestanden die de bot bijhoudt, kunnen uitsluitend door de admins geraadpleegd worden om zodoende tot een juiste reactie op de situatie te komen.

Log bestanden worden niet langer dan 2 weken bewaard. Na deze tijd, worden ze automatisch door de bot verwijderd.


[X] **!join `<kanaal>`**
[X] **!join `<kanaal> <wachtwoord>`**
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
