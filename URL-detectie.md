**website/youtube titels**

Dit is geen commando wat door een gebruiker uitgevoerd kan worden, maar is een passieve activiteit die de bot automatisch uitvoert.

De bot scanned alle berichten die in een kanaal of PM gepost worden en zoekt naar geldige URLs. De bot zal hierop reageren met de titel van de pagina waar de link naar verwijst. Dit onder voorbehoud dat de pagina een (X)HTML document is en ergens in de eerste 16 kilobytes een `<title></title>` tag bevat. Bijvoorbeeld:

    <gekkehenkie> Je kunt even op het forum kijken: http://www.autsider.net/forum/
    <bot> De link van gekkehenkie toont: AutSider Forum - Forumoverzicht

Voor links naar youtube videos geld hetzelfde verhaal, maar hier geeft de bot, indien mogelijk, ook de speelduur van de video aan. Bijvoorbeeld:

    <gekkehenkie> Dit is het beste plaatje in het universum: https://www.youtube.com/watch?v=dQw4w9WgXcQ
    <bot> De link van gekkehenkie toont: Rick Astley - Never Gonna Give You Up - YouTube (speelduur: 3m33s)
