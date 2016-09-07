## Overzicht van ondersteunde commandos

Hier volgt een overzicht van alle ondersteunde bot commandos.
Commandos die gemarkeerd zijn met __*__ zijn beschermd en kunnen uitsluitend uitgevoerd worden door bot beheerders. 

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

Dit commando geeft de gebruiker de link naar deze wiki. Dit is de plek waar alle bot documentation hoort te staan.
De reden waarom de documentatie niet meer in IRC zelf gepresenteerd wordt, is omdat dit er oor zorgt dat de documentatie op twee plekken apart bijgehouden moet worden. Dit is niet erg praktisch. Daarbij kan de documentatie in deze wiki veel uitgebreider en duidelijker gepresenteerd worden.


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
