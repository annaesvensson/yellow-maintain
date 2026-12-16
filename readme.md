# Maintain 1.0.6

Make, improve and maintain extensions. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-maintain/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to make an extension

[Start with an example feature](https://github.com/annaesvensson/yellow-example), [example language](https://github.com/annaesvensson/yellow-english) or [example theme](https://github.com/annaesvensson/yellow-stockholm). It's best to have a look at the code of some extensions in your `system/workers` folder and familiarise yourself with it. Then you can dive into any extension and find a well-known structure in which you can quickly find your way around. For sophisticated extensions there's an [API for developers and designers](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md). Most extensions consist of code, documentation and other files. The [extension settings](#settings-extension) are stored in file `extension.ini`. These extension settings contain information about all the files that should be installed. Did you make a new extension? Create a new repository on [Codeberg](https://codeberg.org/explore/repos?q=yellow-cms&topic=true&sort=moststars), [GitHub](https://github.com/topics/yellow-cms) or one of the many Git hosting platforms. Upload your files to your repository and add the topic `yellow-cms` to your repository.

## How to improve an extension

You can improve extensions and show it to other people. This is a great way to get feedback and to experiment with features. Most extensions start as experimental with `Status: experimental`. Over time you get a better understanding of what people need and can improve extensions. Imagine what the user wants to do and what would make their life easier. Ask yourself, do I need this, do I want this, can I make this better? Remember to focus on people. Not on technical details and lots of features. For sophisticated extensions there's an [API for developers and designers](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md). Also take a look at the [task list](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-task-list.md) and the [style guide](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-style-guide.md). Did you improve the extension by another developer? You have three options. The first option is to fork the relevant repository and send a pull request to the developer. It may or may not be accepted. The second option is to write detailed product feedback to the developer. The third option is to [make a new extension](#how-to-make-an-extension).

## How to maintain an extension

This step is only necessary for extensions with `Status: maintained`. Maintaining informs the [update mechanism](https://github.com/annaesvensson/yellow-update) that a new version of an extension is available. Maintaining also updates extension settings and readme files with the new version number. But most importantly, maintaining ensures that everything works as expected and that code and documentation are always kept up to date.

You can maintain extensions at the [command line](https://github.com/annaesvensson/yellow-install#how-to-use-the-command-line). Make sure that you have completed the [review checklist](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-review-checklist.md) before you begin. Are you ready to maintain your extensions? Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php maintain all`. You can optionally add the name of a folder. This will update the necessary files in the relevant folders. Upload your changes and send a pull request to the repository `annaesvensson/yellow`.

## Examples

Extension settings for a feature:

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

Extension settings for a language:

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

Extension settings for a theme:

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

Showing folders at the command line:

`php yellow.php maintain`  

Maintaining all folders at the command line:

`php yellow.php maintain all`  

Maintaining extensions at the command line:

`php yellow.php maintain yellow-example`  
`php yellow.php maintain yellow-english`  
`php yellow.php maintain yellow-stockholm`  

## Settings

The following settings can be configured in file `system/extensions/yellow-system.ini`:

`MaintainCodeDirectory` = directory with code of extensions  

<a id="settings-extension"></a>The following settings can be configured in file `extension.ini`:

`Extension` = extension name  
`Version` = extension version number  
`Description` = extension description, one short sentence  
`Developer` = responsible developer for the extension  
`Designer` = responsible designer for the extension  
`Contributor` = contributor(s) to the extension, comma separated  
`Tag` = extension tag(s) for categorisation, comma separated  
`DownloadUrl` = extension download address  
`DocumentationUrl` = extension documentation  
`DocumentationLanguage` = extension documentation language(s), comma separated  
`Published` = extension publication date, YYYY-MM-DD format  
`Status` = extension status, [supported status values](#settings-status)  

<a id="settings-status"></a>The following extension status values are supported:

`experimental` = extension is experimental, use at your own risk  
`maintained` = extension is maintained  
`unmaintained` = extension is no longer maintained  
`unassembled` = extension is assembled by toolchain  

<a id="settings-actions"></a>The following file actions are supported:

`create` = create file if not exists  
`update` = overwrite file if exists  
`delete` = delete file if exists  
`optional` = only for first installation  
`additional` = only after first installation  
`careful` = only if not modified  
`compress` = make ZIP file from specified directory  
`multi-language` = use content file from corresponding directory  
