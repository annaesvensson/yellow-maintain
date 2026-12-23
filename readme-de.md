# Maintain 1.0.6

Erweiterungen erstellen, verbessern und pflegen. Erweiterung für Yellow. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man eine Erweiterung installiert

[ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow-maintain/archive/refs/heads/main.zip) und in dein `system/extensions`-Verzeichnis kopieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man eine Erweiterung erstellt

[Beginne mit einer Beispiel-Funktion](https://github.com/annaesvensson/yellow-example), [einer Beispiel-Sprache](https://github.com/annaesvensson/yellow-english) oder [einem Beispiel-Theme](https://github.com/annaesvensson/yellow-stockholm). Am besten schaust du dir den Code von einigen Erweiterungen im `system/workers`-Verzeichnis an und machst dich damit vertraut. Dann kannst du in jede Erweiterung eintauchen und findest eine vertraute Struktur vor, in der du dich schnell zurecht findest. Für anspruchsvolle Erweiterungen gibt es eine [API für Entwickler und Designer](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md). Die meisten Erweiterungen bestehen aus Code, Dokumentation und weiteren Dateien. Die [Erweiterungseinstellungen](#einstellungen-extension) sind in der Datei `extension.ini` gespeichert. Diese Erweiterungseinstellungen enthalten Informationen über alle Dateien die installiert werden sollen. Hast du eine neue Erweiterung erstellt? Erstelle ein neues Repository auf [Codeberg](https://codeberg.org/explore/repos?q=yellow-cms&topic=true&sort=moststars), [GitHub](https://github.com/topics/yellow-cms) oder einer der vielen Git-Hosting-Platformen. Lade deine Dateien in dein Repository hoch und füge das Thema `yellow-cms` zu deinem Repository hinzu.

## Wie man eine Erweiterung verbessert

Du kannst Erweiterungen verbessern und anderen Menschen zeigen. Das ist eine großartige Möglichkeit um Feedback zu erhalten und mit Funktionen zu experimentieren. Die meisten Erweiterungen beginnen experimentell mit `Status: experimental`. Im Laufe der Zeit bekommt man ein besseres Verständnis dafür was Menschen brauchen und kann Erweiterungen verbessern. Stell dir vor was der Benutzer machen möchte und was dessen Leben einfacher machen würde. Frage dich selbst, brauche ich das, will ich das, kann ich das besser machen? Denk daran dich auf Menschen zu konzentrieren. Nicht auf technische Details und viele Funktionen. Für anspruchsvolle Erweiterungen gibt es eine [API für Entwickler und Designer](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md). Schau dir auch mal die [Aufgabenliste](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-task-list.md) und den [Styleguide](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-style-guide.md) an. Hast du die Erweiterung eines anderen Entwicklers verbessert? Du hast drei Möglichkeiten. Die erste Möglichkeit besteht darin, das entsprechende Repository zu forken und dem Entwickler einen Pull-Request zu senden. Der kann akzeptiert werden oder auch nicht. Die zweite Möglichkeit besteht darin, dem Entwickler ausführliches Produktfeedback zu schreiben. Die dritte Möglichkeit besteht darin, [eine neue Erweiterung zu erstellen](#wie-man-eine-erweiterung-erstellt).

## Wie man eine Erweiterung pflegt

Dieser Schritt ist nur für Erweiterungen mit `Status: maintained` erforderlich. Durch das Pflegen wird der [Aktualisierungsmechanismus](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md) darüber informiert, dass eine neue Version einer Erweiterung verfügbar ist. Durch das Pflegen werden ausserdem Erweiterungseinstellungen und Readme-Dateien mit der neuen Versionsnummer aktualisiert. Doch am wichtigsten ist, dass durch das Pflegen sichergestellt wird dass alles wie erwartet funktioniert und dass Code und Dokumentation immer auf dem neusten Stand gehalten werden.

Du kannst Erweiterungen in der [Befehlszeile](https://github.com/annaesvensson/yellow-install/tree/main/readme-de.md#wie-man-die-befehlszeile-benutzt) pflegen. Stelle sicher, dass du die [Überprüfungscheckliste](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-review-checklist.md) ausgefüllt hast, bevor du damit beginnst. Bist du bereit deine Erweiterungen zu pflegen? Öffne ein Terminalfenster. Gehe ins Installations-Verzeichnis, dort wo sich die Datei `yellow.php` befindet. Gib ein `php yellow.php maintain all`. Du kannst wahlweise den Namen eines Verzeichnisses angeben. Das aktualisiert die notwendigen Dateien in den entsprechenden Verzeichnissen. Lade deine Änderungen hoch und sende einen Pull-Request an das Repository `annaesvensson/yellow`.

## Beispiele

Erweiterungseinstellungen für eine Funktion:

~~~
# Yellow extension settings

Extension: Example
Version: 1.0.2
Description: Example feature. Extension for Yellow.
Developer: Anna Svensson
Contributor: Giovanni Salmeri, Mark Seuffert, Steffen Schultz
Tag: example, feature
DownloadUrl: https://github.com/annaesvensson/yellow-example/archive/refs/heads/main.zip
DocumentationUrl: https://github.com/annaesvensson/yellow-example
Published: 2026-09-25 19:26:46
Status: experimental
system/workers/example.php: example.php, create, update
~~~

Erweiterungseinstellungen für eine Sprache:

~~~
# Yellow extension settings

Extension: English
Version: 1.0.6
Description: English language. Extension for Yellow.
Developer: Anna Svensson
Contributor: Mark Seuffert
Tag: example, language
DownloadUrl: https://github.com/annaesvensson/yellow-english/archive/refs/heads/main.zip
DocumentationUrl: https://github.com/annaesvensson/yellow-english
Published: 2026-12-15 22:35:33
Status: experimental
system/workers/english.php: english.php, create, update
~~~

Erweiterungseinstellungen für ein Theme:

~~~
# Yellow extension settings

Extension: Stockholm
Version: 1.0.2
Description: Stockholm is a clean theme. Extension for Yellow.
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

Vorhandene Verzeichnisse in der Befehlszeile anzeigen:

`php yellow.php maintain`  

Alle Verzeichnisse in der Befehlszeile pflegen:

`php yellow.php maintain all`  

Erweiterungen in der Befehlszeile pflegen:

`php yellow.php maintain yellow-example`  
`php yellow.php maintain yellow-english`  
`php yellow.php maintain yellow-stockholm`  

## Einstellungen

Die folgenden Einstellungen können in der Datei `system/extensions/yellow-system.ini` vorgenommen werden:

`MaintainCodeDirectory` = Verzeichnis mit dem Code der Erweiterungen  

<a id="einstellungen-extension"></a>Die folgenden Einstellungen können in der Datei `extension.ini` vorgenommen werden:

`Extension` = Name der Erweiterung  
`Version` = Versionsnummer der Erweiterung  
`Description` = Beschreibung der Erweiterung, ein kurzer Satz  
`Developer` = verantwortlicher Entwickler der Erweiterung  
`Designer` = verantwortlicher Designer der Erweiterung  
`Contributor` = Mitarbeiter an der Erweiterung, durch Komma getrennt  
`Tag` = Tags zur Kategorisierung der Erweiterung, durch Komma getrennt  
`DownloadUrl` = Adresse zum Herunterladen der Erweiterung  
`DocumentationUrl` = Dokumentation der Erweiterung  
`DocumentationLanguage` = Dokumentationssprachen der Erweiterung, durch Komma getrennt  
`Published` = Veröffentlichungsdatum der Erweiterung, JJJJ-MM-TT Format  
`Status` = Status der Erweiterung, [unterstützte Statuswerte](#einstellungen-status)  

<a id="einstellungen-status"></a>Die folgenden Erweiterungs-Statuswerte werden unterstützt:

`experimental` = Erweiterung ist experimentell, Nutzung auf eigene Gefahr  
`maintained` = Erweiterung wird gepflegt  
`unmaintained` = Erweiterung wird nicht mehr gepflegt  
`unassembled` = Erweiterung wird durch Werkzeugkette zusammengebaut  

<a id="einstellungen-actions"></a>Die folgenden Dateiaktionen werden unterstützt:

`create` = Datei erstellen falls nicht vorhanden  
`update` = Datei überschreiben falls vorhanden  
`delete` = Datei löschen falls vorhanden  
`optional` = nur bei Neuinstallation  
`additional` = nur nach Neuinstallation  
`careful` = nur falls nicht verändert  
`compress` = ZIP-Datei aus dem angegebenen Verzeichnis erstellen  
`multi-language` = Inhaltsdatei aus dem entsprechenden Verzeichnis verwenden  
