# Maintain 1.0.6

Göra, förbättra och underhålla tillägg. Tillägg för Yellow. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Skärmdump" /></p>

## Hur man installerar ett tillägg

[Ladda ner ZIP-filen](https://github.com/annaesvensson/yellow-maintain/archive/refs/heads/main.zip) och kopiera den till din `system/extensions` mapp. [Läs mer om tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md).

## Hur man gör ett tillägg

[Börja med en exempel-funktion](https://github.com/annaesvensson/yellow-example), [ett exempel-språk](https://github.com/annaesvensson/yellow-stockholm) eller [ett exempel-tema](https://github.com/annaesvensson/yellow-stockholm). Det är bäst att titta på koden för några tillägg i `system/workers` mappen och bekanta dig med den. Sen kan du dyka in i vilket tillägg som helst och hitta en välbekant struktur som du snabbt kan hitta runt i. För sofistikerade tillägg finns det ett [API för utvecklare och formgivare](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md). De flesta tillägg består av kod, dokumentation och andra filer. [Tilläggsinställningar](#inställningar-extension) lagras i filen `extension.ini`. Dessa tilläggsinställningar innehåller information om alla filer som ska installeras. Gjorde du ett nytt tillägg? Skapa ett nytt repository på [Codeberg](https://codeberg.org/explore/repos?q=yellow-cms&topic=true&sort=moststars), [GitHub](https://github.com/topics/yellow-cms) eller någon av de många Git-hostingplattformarna. Ladda upp dina filer till ditt repository och lägg till temat `yellow-cms` i ditt repository.

## Hur man förbättrar ett tillägg

Du kan förbättra tillägg och visa dem för andra människor. Det här är ett bra sätt att få feedback och att experimentera med funktioner. De flesta tillägg börjar som experimentella med `Status: experimental`. Med tiden får man en bättre förståelse för vad människor behöver och kan förbättra tillägg. Föreställ dig vad användaren vill göra och vad som skulle göra deras liv enklare. Fråga dig själv, behöver jag det här, vill jag det här, kan jag göra det här bättre? Kom ihåg att fokusera på människor. Inte på tekniska detaljer och massor av funktioner. För sofistikerade tillägg finns det ett [API för utvecklare och formgivare](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md). Ta också en titt på [uppgiftslistan](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-task-list.md) och [stilguiden](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-style-guide.md). Förbättrade du ett tillägg från en annan utvecklare? Du har tre alternativ. Det första alternativet är att göra en fork av relevanta repository och skicka en pull-request till utvecklaren. Den kan accepteras eller inte. Det andra alternativet är att skriva detaljerad produktfeedback till utvecklaren. Det tredje alternativet är att [göra ett nytt tillägg](#hur-man-gör-ett-tillägg).

## Hur man underhåller ett tillägg

Detta steg är endast nödvändigt för tillägg med `Status: maintained`. Underhållning informerar [uppdateringsmekanismen](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md) om att en ny version av ett tillägg är tillgänglig. Underhållning uppdaterar dessutom tilläggsinställningar och readme-filer med det nya versionsnumret. Dock viktigast av allt är att underhållning säkerställer att allt fungerar som förväntat och att kod och dokumentation alltid hålls uppdaterade.

Du kan underhålla tillägg på [kommandoraden](https://github.com/annaesvensson/yellow-install/tree/main/readme-sv.md#hur-man-använder-kommandoraden). Se till att du har fyllt i [kontrollistan](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-review-checklist.md) innan du börjar. Är du redo att underhålla dina tillägg? Öppna ett terminalfönster. Gå till installationsmappen där filen `yellow.php` finns. Skriv `php yellow.php maintain all`. Du kan valfritt lägga till namnet på en mapp. Detta uppdaterar nödvändiga filerna i relevanta mapparna. Ladda upp dina ändringar och skicka en pull-request till repository `annaesvensson/yellow`.

## Exempel

Tilläggsinställningar för ett experimentellt tillägg:

~~~
# Yellow extension settings

Extension: Example
Version: 1.0.2
Description: Example feature for Yellow.
Developer: Anna Svensson
Contributor: Giovanni Salmeri, Mark Seuffert, Steffen Schultz
Tag: example, feature
DownloadUrl: https://github.com/annaesvensson/yellow-example/archive/refs/heads/main.zip
DocumentationUrl: https://github.com/annaesvensson/yellow-example
Published: 2026-09-25 19:26:46
Status: experimental
system/workers/example.php: example.php, create, update
~~~

Tilläggsinställningar för en funktion med flera filer:

~~~
# Yellow extension settings

Extension: English
Version: 1.0.6
Description: English language.
Developer: Anna Svensson
Contributor: Mark Seuffert
Tag: example, language
DownloadUrl: https://github.com/annaesvensson/yellow-english/archive/refs/heads/main.zip
DocumentationUrl: https://github.com/annaesvensson/yellow-english
Published: 2026-12-15 22:35:33
Status: experimental
system/workers/english.php: english.php, create, update
~~~

Tilläggsinställningar för ett tema med flera filer:

~~~
# Yellow extension settings

Extension: Stockholm
Version: 1.0.2
Description: Stockholm is a clean theme.
Designer: Anna Svensson
Tag: example, theme
DownloadUrl: https://github.com/annaesvensson/yellow-stockholm/archive/refs/heads/main.zip
DocumentationUrl: https://github.com/annaesvensson/yellow-stockholm
DocumentationLanguage: en, de, sv
Published: 2026-09-27 01:13:39
Status: experimental
system/workers/stockholm.php: stockholm.php, create, update
system/themes/stockholm.css: stockholm.css, create, update, careful
system/themes/stockholm.png: stockholm.png, create
system/themes/stockholm-opensans-bold.woff: stockholm-opensans-bold.woff, create, update, careful
system/themes/stockholm-opensans-light.woff: stockholm-opensans-light.woff, create, update, careful
system/themes/stockholm-opensans-regular.woff: stockholm-opensans-regular.woff, create, update, careful
~~~

Visar mappar på kommandoraden:

`php yellow.php maintain`  

Underhålla alla mappar på kommandoraden:

`php yellow.php maintain all`  

Underhålla tillägg på kommandoraden:

`php yellow.php maintain yellow-example`  
`php yellow.php maintain yellow-english`  
`php yellow.php maintain yellow-stockholm`  

## Inställningar

Följande inställningar kan konfigureras i filen `system/extensions/yellow-system.ini`:

`MaintainCodeDirectory` = mapp med kod för tillägg  

<a id="inställningar-extension"></a>Följande inställningar kan konfigureras i filen `extension.ini`:

`Extension` = tilläggets namn  
`Version` = tilläggets versionsnummer  
`Description` = tilläggets beskrivning, en kort mening  
`Developer` = ansvarig utvecklare för tillägget  
`Designer` = ansvarig formgivare för tillägget  
`Contributor` = medarbetare till tillägget, kommaseparerade  
`Tag` = taggar för kategorisering av tillägget, kommaseparerade  
`DownloadUrl` = tilläggets nedladdningsadress  
`DocumentationUrl` = tilläggets dokumentation  
`DocumentationLanguage` = tilläggets dokumentationsspråk, kommaseparerade  
`Published` = tilläggets publiceringsdatum, ÅÅÅÅ-MM-DD format  
`Status` = tilläggets status, [stödda statusvärden](#inställningar-status)  

<a id="inställningar-status"></a>Följande statusvärden stöds:

`experimental` = tillägget är experimentellt, användning på egen risk  
`maintained` = tillägget underhålls  
`unmaintained` = tillägget underhålls inte längre  
`unassembled` = tillägget sätts ihop av verktygskedjan  

<a id="inställningar-actions"></a> Följande filåtgärder stöds:

`create` = skapa fil om den inte finns  
`update` = skriv över fil om den inte finns  
`delete` = ta bort fil om den inte finns  
`optional` = endast för första installationen  
`additional` = endast efter första installationen  
`careful` = endast om den inte ändras  
`compress` = skapa ZIP-fil från angivna mappen  
`multi-language` = använda innehållsfil från motsvarande mappen  
