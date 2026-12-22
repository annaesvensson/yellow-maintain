# Yellow API for developers and designers

We <3 people who code.

[1. Folders](#folders)  
[2. Objects](#objects)  
[3. Events](#events)  
[4. Tools](#tools)  
[5. Debugging](#debugging)  

## Folders

You can edit your website in a text editor. The `content` folder contains the content files of the website. You can edit your website here. The `media` folder contains the media files of the website. You can store your images and files here. The `system` folder contains the system files of the website. You can configure the system settings here. 

``` box-drawing {aria-hidden=true}
├── content               = content files
│   ├── 1-home            = home page
│   └── shared            = shared pages
├── media                 = media files
│   ├── downloads         = files for download
│   ├── images            = image files for content
│   └── thumbnails        = image thumbnails for content
└── system                = system files
    ├── extensions        = configurable extension files, for example INI
    ├── layouts           = configurable layout files, for example HTML
    ├── themes            = configurable theme files, for example CSS
    └── workers           = files for developers and designers
```

The following folders are available:

`content` = [content files of the website](#content)  
`media` = [media files of the website](#media)  
`system` = [system files of the website](#system)  

The following files are important for the functionality of the website:

`system/extensions/yellow-system.ini` = file with system settings  
`system/extensions/yellow-language.ini` = file with language settings  
`system/extensions/yellow-user.ini` = file with user settings  
`system/extensions/yellow-update-installed.ini` = file with update settings for installed extensions  
`system/extensions/yellow-update-maintained.ini` = file with update settings for maintained extensions  
`system/extensions/yellow-website.log` = log file of the website  

### Content

You can store content files in the `content` folder. Every folder has a file called `page.md`. Files and folders may have a numerical prefix for sorting, for example `2020-04-07-blog-example.md`. Prefix and suffix are removed from the URL, so that it looks better. While most folders are available on your website, there are two exceptions. The `content/1-home` folder is solely responsible for the home page, so it must not contain any subfolders. The `content/shared` folder contains special pages that can be included in other pages, for example a page footer.

### Media

You can store media files in the `media` folder. The `media/downloads` folder contains files for download. The `media/images` folder contains images. The `media/thumbnails` folder contains image thumbnails. You can also create additional folders and organise media files as you like. The image formats GIF, JPEG, PNG and SVG are supported. Although this is only a limitation of the current image detection code, which detects the width and height of well-known image formats, not of the file system. Essentially, any media file can be downloaded from the website.

### System

You can customise system files in the `system` folder. The `system/extensions` folder contains configuration files and the log file of the website. You can change the appearance of your website in the `system/layouts` folder and `system/themes` folder. A website may have HTML, CSS, JavaScript and other files, which are commonly referred to as assets. You can change these files as you like or delete them if you don't need them. Direct access to the `system` folder is not allowed. That's why assets are available via the virtual location `/assets/`.

## Objects

With the help of the API you have access to the files, settings and extensions. The API is divided into several objects and basically reflects the file system. There's `$this->yellow->content` to access content files, `$this->yellow->media` to access media files and `$this->yellow->system` to access system settings. There are a few other objects, for example to access the current page. If you would like to know how objects work in detail, you can find the code of the API in file `system/workers/core.php`.

``` box-drawing {aria-hidden=true}
┌────────────────────┐     ┌───────────────────────┐
│ Web browser        │     │ Command line          │
└────────────────────┘     └───────────────────────┘
         │                            │
         ▼                            ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ API                                                                        │
│                                                                            │
│ $this->yellow            $this->yellow->system    $this->yellow->extension │
│ $this->yellow->content   $this->yellow->language  $this->yellow->lookup    │ 
│ $this->yellow->media     $this->yellow->user      $this->yellow->toolbox   │
│                          $this->yellow->page                               │
└────────────────────────────────────────────────────────────────────────────┘
          │                           │                           │  
          ▼                           ▼                           ▼ 
┌────────────────────┐     ┌───────────────────────┐    ┌────────────────────┐
│ Files              │     │ Settings              │    │ Extensions         │
└────────────────────┘     └───────────────────────┘    └────────────────────┘
```

The following objects are available:

`$this->yellow` = [access to API](#yellow)  
`$this->yellow->content` = [access to content files](#yellow-content)  
`$this->yellow->media` = [access to media files](#yellow-media)  
`$this->yellow->system` = [access to system settings](#yellow-system)  
`$this->yellow->language` = [access to language settings](#yellow-language)  
`$this->yellow->user` = [access to user settings](#yellow-user)  
`$this->yellow->extension` = [access to extensions](#yellow-extension)  
`$this->yellow->lookup` = [access to lookup and normalisation methods](#yellow-lookup)  
`$this->yellow->toolbox` = [access to toolbox with helper methods](#yellow-toolbox)  
`$this->yellow->page` = [access to current page](#yellow-page)  

The following classes are available:

`YellowPage` = [access to a page and its page settings](#yellow-page)  
`YellowPageCollection` = [collection of multiple pages](#yellow-page-collection)  

### Yellow

The class `Yellow` gives access to the API. The following methods are available:

`command` `getLayoutArguments` `layout` `load` `request`

---

Description of methods and arguments:

`yellow->load(): void`  
Handle initialisation

`yellow->request(): int`  
Handle request from web browser

`yellow->command($line = ""): int`  
Handle command from command line

`yellow->layout($name, $arguments = null): void`  
Include layout

`yellow->getLayoutArguments($sizeMin = 9): array`  
Return layout arguments

---

Example code for handling a request from web browser:

``` php
$yellow = new YellowCore();
$yellow->load();
$yellow->request();
```

### Yellow content

The class `YellowContent` gives access to content files. The following methods are available:

`clean` `find` `index` `multi` `path` `top`

---

Description of methods and arguments:

`content->find($location, $absoluteLocation = false): YellowPage|null`  
Return [page](#yellow-page), null if not found

`content->index($showInvisible = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with pages of the website

`content->top($showInvisible = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with top-level navigation

`content->path($location, $absoluteLocation = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with path ancestry

`content->multi($location, $absoluteLocation = false, $showInvisible = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with multiple languages in multi language mode

`content->clean(): YellowPageCollection`  
Return [page collection](#yellow-page-collection) that is empty

---

Layout file for showing content files:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<?php $pages = $this->yellow->content->index() ?>
<?php $this->yellow->page->setLastModified($pages->getModified()) ?>
<ul>
<?php foreach ($pages as $page): ?>
<li><?php echo $page->getLocation(true) ?></li>
<?php endforeach ?>
</ul>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow media

The class `YellowMedia` gives access to media files. The following methods are available:

`clean` `index` `find`

---

Description of methods and arguments:

`media->find($location, $absoluteLocation = false): YellowPage|null`  
Return [page](#yellow-page) with media file information, null if not found

`media->index($showInvisible = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with media files

`media->clean(): YellowPageCollection`  
Return [page collection](#yellow-page-collection) that is empty

---

Layout file for showing media files:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<?php $files = $this->yellow->media->index() ?>
<?php $this->yellow->page->setLastModified($files->getModified()) ?>
<ul>
<?php foreach ($files as $file): ?>
<li><?php echo $file->getLocation(true) ?></li>
<?php endforeach ?>
</ul>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow system

The class `YellowSystem` gives access to system settings. The following methods are available:

`get` `getDifferent` `getHtml` `getModified` `getSettings` `isExisting` `save` `set` `setDefault`

---

Description of methods and arguments:

`system->save($fileName, $settings): bool`  
Save system settings to file

`system->setDefault($key, $value): void`  
Set default system setting

`system->set($key, $value): void`  
Set system setting

`system->get($key): string`  
Return system setting

`system->getHtml($key): string`  
Return system setting, HTML encoded

`system->getDifferent($key): string`  
Return different value for system setting

`system->getSettings($filterStart = "", $filterEnd = ""): array`  
Return system settings

`system->getModified($httpFormat = false): int|string`  
Return system settings modification date, Unix time or HTTP format

`system->isExisting($key): bool`  
Check if system setting exists

---

Layout file for showing system settings:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<p>
<?php echo "Sitename: ".$this->yellow->system->getHtml("sitename")."<br />" ?>
<?php echo "Name: ".$this->yellow->system->getHtml("author")."<br />" ?>
<?php echo "Email: ".$this->yellow->system->getHtml("email")."<br />" ?>
</p>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow language

The class `YellowLanguage` gives access to language settings. The following methods are available:

`getDateFormatted` `getDateRelative` `getDateStandard` `getModified` `getSettings` `getText` `getTextHtml` `isExisting` `isText` `setDefaults` `setText`

---

Description of methods and arguments:

`language->setDefaults($lines): void`  
Set default language settings

`language->setText($key, $value, $language): void`  
Set language setting

`language->getText($key, $language = ""): string`  
Return language setting

`language->getTextHtml($key, $language = ""): string`  
Return language setting, HTML encoded

`language->getDateStandard($text, $language = ""): string`  
Return text as language specific date, convert to one of the standard formats

`language->getDateRelative($timestamp, $format, $daysLimit, $language = ""): string`  
Return Unix time as [date](https://www.php.net/manual/en/function.date.php), relative to today

`language->getDateFormatted($timestamp, $format, $language = ""): string`  
Return Unix time as [date](https://www.php.net/manual/en/function.date.php)

`language->getSettings($filterStart = "", $filterEnd = "", $language = ""): array`  
Return language settings

`language->getModified($httpFormat = false): int|string`  
Return language settings modification date, Unix time or HTTP format

`language->isText($key, $language = ""): bool`  
Check if language setting exists

`language->isExisting($language): bool`  
Check if language exists

---

Layout file for showing language settings:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<p>
<?php foreach ($this->yellow->toolbox->enumerate("language") as $language): ?>
<?php echo $this->yellow->language->getTextHtml("languageDescription", $language) ?><br />
<?php endforeach ?>
</p>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow user

The class `YellowUser` gives access to user settings. The following methods are available:

`getModified` `getSettings` `getUser` `getUserHtml` `isExisting` `isUser` `remove` `save` `setUser`

---

Description of methods and arguments:

`user->save($fileName, $email, $settings): bool`  
Save user settings to file

`user->remove($fileName, $email): bool`  
Remove user settings from file

`user->setUser($key, $value, $email): void`  
Set user setting

`user->getUser($key, $email = ""): string`  
Return user setting

`user->getUserHtml($key, $email = ""): string`  
Return user setting, HTML encoded

`user->getSettings($email = ""): array`  
Return user settings

`user->getModified($httpFormat = false): int|string`  
Return user settings modification date, Unix time or HTTP format

`user->isUser($key, $email = ""): bool`  
Check if user setting exists

`user->isExisting($email): bool`  
Check if user exists

---

Layout file for showing user settings:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<p>
<?php foreach ($this->yellow->toolbox->enumerate("email") as $email): ?>
<?php echo $this->yellow->user->getUserHtml("name", $email) ?> - 
<?php echo $this->yellow->user->getUserHtml("status", $email) ?><br />
<?php endforeach ?>
</p>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow extension

The class `YellowExtension` gives access to installed extensions. The following methods are available:

`get` `getModified` `isExisting`

---

Description of methods and arguments:

`extension->get($key): object`  
Return extension

`extension->getModified($httpFormat = false): int|string`  
Return extensions modification date, Unix time or HTTP format

`extension->isExisting($key): bool`  
Check if extension exists

---

Layout file for showing installed extensions:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<p>
<?php foreach($this->yellow->extension->data as $key=>$value): ?>
<?php echo htmlspecialchars($key." ".$value["version"]) ?><br />
<?php endforeach ?>
</p>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow lookup

The class `YellowLookup` gives access to lookup and normalisation methods. The following methods are available:

`findContentLocationFromFile` `findFileFromContentLocation` `findFileFromMediaLocation` `findFileFromSystemLocation` `findMediaDirectory` `findMediaLocationFromFile` `findSystemLocationFromFile` `getHtmlAttributes` `getUrlInformation` `isCommandLine` `isContentFile` `isFileLocation` `isMediaFile` `isSystemFile` `isValidFile` `normaliseAddress` `normaliseArguments` `normaliseClass` `normaliseData` `normaliseHeaders` `normaliseInput` `normaliseLocation` `normaliseName` `normalisePath` `normaliseUrl`

---

Description of methods and arguments:

`lookup->findContentLocationFromFile($fileName): string`  
Return content location from file path

`lookup->findFileFromContentLocation($location, $directory = false): string`  
Return file path from content location

`lookup->findMediaLocationFromFile($fileName): string`  
Return media location from file path

`lookup->findFileFromMediaLocation($location): string`  
Return file path from media location

`lookup->findMediaDirectory($key): string`  
Return media directory from a system setting

`lookup->findSystemLocationFromFile($fileName): string`  
Return system location from file path, for virtually mapped system files

`lookup->findFileFromSystemLocation($location): string`  
Return file path from system location, for virtually mapped system files

`lookup->normaliseName($text, $removePrefix = false, $removeExtension = false, $filterStrict = false): string`  
Normalise name

`lookup->normaliseData($text, $type = "html", $filterStrict = true): string`  
Normalise elements and attributes in HTML/SVG data

`lookup->normaliseAddress($input, $type = "mail", $filterStrict = true): string`  
Normalise name and email for a single address

`lookup->normaliseHeaders($input, $type = "mime", $filterStrict = true): string`  
Normalise fields in MIME headers

`lookup->normaliseInput($input, $type = "text"): string`  
Normalise input from request argument

`lookup->normaliseClass($text): string`  
Normalise CSS class

`lookup->normalisePath($text): string`  
Normalise relative path tokens

`lookup->normaliseLocation($location, $pageLocation, $filterStrict = true): string`  
Normalise location, make absolute location

`lookup->normaliseArguments($text, $filterStrict = true): string`  
Normalise location arguments

`lookup->normaliseUrl($scheme, $address, $base, $location, $filterStrict = true): string`  
Normalise URL, make absolute URL

`lookup->getUrlInformation($url): string`  
Return URL information

`lookup->getHtmlAttributes($text) : string`  
Return HTML attributes from generic Markdown attributes

`lookup->isFileLocation($location): bool`  
Check if location is specifying file or directory

`lookup->isValidFile($fileName): bool`  
Check if file is valid

`lookup->isContentFile($fileName): bool`  
Check if content file

`lookup->isMediaFile($fileName): bool`  
Check if media file

`lookup->isSystemFile($fileName): bool`  
Check if system file

`lookup->isCommandLine(): bool`  
Check if running at command line

---

Layout file for showing image paths:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<p>
<?php $pathInstall = $this->yellow->system->get("coreServerInstallDirectory") ?>
<?php $pathImages = $this->yellow->lookup->findMediaDirectory("coreImageLocation") ?>
<?php $pathThumbs = $this->yellow->lookup->findMediaDirectory("coreThumbnailLocation") ?>
<?php echo "Image files: ".htmlspecialchars($pathInstall.$pathImages)."<br />" ?>
<?php echo "Image thumbnails: ".htmlspecialchars($pathInstall.$pathThumbs)."<br />" ?>
</p>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow toolbox

The class `YellowToolbox` gives access to a toolbox with helper methods. The following methods are available:

`appendFile` `copyFile` `createTextDescription` `deleteDirectory` `deleteFile` `enumerate` `getCookie` `getDirectoryEntries` `getDirectoryEntriesRecursive` `getDirectoryInformation` `getDirectoryInformationRecursive` `getFileModified` `getFileSize` `getFileType` `getLocationArguments` `getServer` `getTextArguments` `getTextLines` `getTextList` `log` `mail` `modifyFile` `readFile` `renameDirectory` `renameFile` `validate` `writeFile`

---

Description of methods and arguments:

`toolbox->getCookie($key): string`  
Return browser cookie from from current HTTP request  

`toolbox->getServer($key): string`  
Return server argument from current HTTP request

`toolbox->getLocationArguments(): string`  
Return location arguments from current HTTP request

`toolbox->getDirectoryEntries($path, $regex = "/.*/", $sort = true, $directories = true, $includePath = true): array`  
Return files and directories

`toolbox->getDirectoryEntriesRecursive($path, $regex = "/.*/", $sort = true, $directories = true, $includePath = true, $levelMax = 0): array`  
Return files and directories recursively

`toolbox->getDirectoryInformation($path): array`  
Return directory information, modification date and file count

`toolbox->getDirectoryInformationRecursive($path, $levelMax = 0): array`  
Return directory information recursively, modification date and file count

`toolbox->readFile($fileName, $sizeMax = 0): string`  
Read file, empty string if not found  

`toolbox->writeFile($fileName, $fileData, $mkdir = false): bool`  
Write file  

`toolbox->appendFile($fileName, $fileData, $mkdir = false): bool`  
Append file  

`toolbox->copyFile($fileNameSource, $fileNameDestination, $mkdir = false): bool`  
Copy file  

`toolbox->renameFile($fileNameSource, $fileNameDestination, $mkdir = false): bool`  
Rename file  

`toolbox->renameDirectory($pathSource, $pathDestination, $mkdir = false): bool`  
Rename directory  

`toolbox->deleteFile($fileName, $pathTrash = ""): bool`  
Delete file  

`toolbox->deleteDirectory($path, $pathTrash = ""): bool`  
Delete directory  

`toolbox->modifyFile($fileName, $modified): bool`  
Set file/directory modification date, Unix time  

`toolbox->getFileModified($fileName): int`  
Return file/directory modification date, Unix time  

`toolbox->getFileSize($fileName): int`  
Return file size

`toolbox->getFileType($fileName): string`  
Return file type

`toolbox->getTextLines($text): array`  
Return lines from text, including newline  

`toolbox->getTextList($text, $separator, $size): array`  
Return array of specific size from text  

`toolbox->getTextArguments($text, $optional = "-", $sizeMin = 9): array`  
Return array of variable size from text, space separated  

`toolbox->createTextDescription($text, $lengthMax = 0, $removeHtml = true, $endMarker = "", $endMarkerText = ""): string`  
Create text description, with or without HTML

`toolbox->enumerate($action, $context = ""): array`  
Return possible values

`toolbox->validate($action, $data): string`  
Validate input data

`toolbox->mail($action, $headers, $message): bool`  
Send email message

`toolbox->log($action, $message): void`  
Write information to log file

---

Layout file for showing directory:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<ul>
<?php $path = $this->yellow->system->get("coreExtensionDirectory") ?>
<?php foreach($this->yellow->toolbox->getDirectoryEntries($path, "/.*/", true, false) as $entry): ?>
<li><?php echo htmlspecialchars($entry) ?></li>
<?php endforeach ?>
</ul>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow page

The class `YellowPage` gives access to a page and its page settings. The following methods are available:

`error` `get` `getChildren` `getChildrenRecursive` `getContentHtml` `getContentRaw` `getDate` `getDateFormatted` `getDateFormattedHtml` `getDateHtml` `getDateRelative` `getDateRelativeHtml` `getExtraHtml` `getHeader` `getHomeLocation` `getHtml` `getLastModified` `getLocation` `getModified` `getPage` `getPages` `getParent` `getParentTop` `getRequest` `getRequestHtml` `getSiblings` `getStatusCode` `getUrl` `isActive` `isAvailable` `isCacheable` `isError` `isExisting` `isHeader` `isPage` `isRequest` `isVisible` `set` `status`

---

Description of methods and arguments:

`page->set($key, $value): void`  
Set page setting

`page->get($key): string`  
Return page setting 

`page->getHtml($key): string`  
Return page setting, HTML encoded  

`page->getDate($key, $format = ""): string`  
Return page setting as language specific date  

`page->getDateHtml($key, $format = ""): string`  
Return page setting as language specific date, HTML encoded  

`page->getDateRelative($key, $format = "", $daysLimit = 30): string`  
Return page setting as language specific date, relative to today

`page->getDateRelativeHtml($key, $format = "", $daysLimit = 30): string`  
Return page setting as language specific date, relative to today, HTML encoded

`page->getDateFormatted($key, $format): string`  
Return page setting as [date](https://www.php.net/manual/en/function.date.php)  

`page->getDateFormattedHtml($key, $format): string`  
Return page setting as [date](https://www.php.net/manual/en/function.date.php), HTML encoded  

`page->getContentRaw(): string`  
Return page content data, raw format

`page->getContentHtml(): string`  
Return page content data, HTML encoded

`page->getExtraHtml($name): string`  
Return page extra data, HTML encoded

`page->getParent(): YellowPage|null`  
Return parent page, null if none

`page->getParentTop($homeFallback = false): YellowPage|null`  
Return top-level parent page, null if none

`page->getSiblings($showInvisible = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with pages on the same level

`page->getChildren($showInvisible = false): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with child pages

`page->getChildrenRecursive($showInvisible = false, $levelMax = 0): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with child pages recursively

`page->getPages($key): YellowPageCollection`  
Return [page collection](#yellow-page-collection) with additional pages

`page->getPage($key): YellowPage`  
Return shared page

`page->getUrl($canonicalUrl = false): string`  
Return page URL

`page->getLocation($absoluteLocation = false): string`  
Return page location

`page->getHomeLocation($absoluteLocation = false): string`  
Return home page location

`page->getRequest($key): string`  
Return page request argument

`page->getRequestHtml($key): string`  
Return page request argument, HTML encoded

`page->getHeader($key): string`  
Return page response header

`page->getModified($httpFormat = false): int|string`  
Return page modification date, Unix time or HTTP format

`page->getLastModified($httpFormat = false): int|string`  
Return last modification date, Unix time or HTTP format

`page->getStatusCode($httpFormat = false): int|string`  
Return page status code, number or HTTP format

`page->status($statusCode, $location = ""): void`  
Respond with status code, no page content

`page->error($statusCode, $errorMessage = ""): void`  
Respond with error page

`page->isAvailable(): bool`  
Check if page is available

`page->isVisible(): bool`  
Check if page is visible

`page->isActive(): bool`  
Check if page is within current HTTP request

`page->isCacheable(): bool`  
Check if page is cacheable

`page->isError(): bool`  
Check if page with error

`page->isExisting($key): bool`  
Check if page setting exists  

`page->isRequest($key): bool`  
Check if request argument exists

`page->isHeader($key): bool`  
Check if response header exists

`page->isPage($key): bool`  
Check if shared page exists  

---

Layout file for showing page content:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<?php echo $this->yellow->page->getContentHtml() ?>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow page collection

The class `YellowPageCollection` handles a collection of multiple pages. The following methods are available:

`append` `diff` `filter` `getFilter` `getModified` `getPageNext` `getPagePrevious` `getPaginationCount` `getPaginationLocation` `getPaginationNext` `getPaginationNumber` `getPaginationPrevious` `group` `intersect` `isEmpty` `isPagination` `limit` `match` `merge` `paginate` `prepend` `remove` `reverse` `shuffle` `similar` `sort`

---

Description of methods and arguments:

`pages->append($page): void`  
Append page to end of page collection

`pages->prepend($page): void`  
Prepend page to start of page collection

`pages->remove($page): YellowPageCollection`  
Remove page from page collection

`pages->filter($key, $value, $exactMatch = true): YellowPageCollection`  
Filter page collection by page setting

`pages->match($regex = "/.*/", $filterByLocation = true): YellowPageCollection`  
Filter page collection by location or file

`pages->similar($page: YellowPageCollection`  
Sort page collection by settings similarity

`pages->sort($key, $ascendingOrder = true): YellowPageCollection`  
Sort page collection by page setting

`pages->group($key, $ascendingOrder = true, $format = ""): array`  
Group page collection by page setting, return array with multiple collections

`pages->merge($input): YellowPageCollection`  
Calculate union, merge page collection

`pages->intersect($input): YellowPageCollection`  
Calculate intersection, remove pages that are not present in another page collection

`pages->diff($input): YellowPageCollection`  
Calculate difference, remove pages that are present in another page collection

`pages->limit($pagesMax): YellowPageCollection`  
Limit the number of pages in page collection

`pages->reverse(): YellowPageCollection`  
Reverse page collection

`pages->shuffle(): YellowPageCollection`  
Randomize page collection

`pages->paginate($limit): YellowPageCollection`  
Paginate page collection

`pages->getPaginationNumber(): int`  
Return current page number in pagination

`pages->getPaginationCount(): int`  
Return highest page number in pagination

`pages->getPaginationLocation($absoluteLocation = true, $pageNumber = 1): string`  
Return location for a page in pagination

`pages->getPaginationPrevious($absoluteLocation = true): string`  
Return location for previous page in pagination

`pages->getPaginationNext($absoluteLocation = true): string`  
Return location for next page in pagination

`pages->getPagePrevious($page): YellowPage|null`  
Return previous page in collection, null if none

`pages->getPageNext($page): YellowPage|null`  
Return next page in collection, null if none

`pages->getFilter(): string`  
Return current page filter

`pages->getModified($httpFormat = false): int|string`  
Return page collection modification date, Unix time or HTTP format

`pages->isPagination(): bool`  
Check if there is a pagination

`pages->isEmpty(): bool`  
Check if page collection is empty

---

Layout file for showing three random pages:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<?php $pages = $this->yellow->content->index()->shuffle()->limit(3) ?>
<?php $this->yellow->page->setLastModified($pages->getModified()) ?>
<ul>
<?php foreach ($pages as $page): ?>
<li><?php echo $page->getHtml("title") ?></li>
<?php endforeach ?>
</ul>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

### Yellow string

The following functions extend PHP string functions and array functions:

`is_array_empty` `is_string_empty` `strlenu` `strposu` `strrposu` `strtoloweru` `strtoupperu` `substru`

---

Description of functions and arguments:

`strtoloweru($string): string`  
Make string lowercase, UTF-8 compatible

`strtoupperu($string): string`  
Make string uppercase, UTF-8 compatible

`strlenu($string): int` + `strlenb($string): int`  
Return string length, UTF-8 characters or bytes

`strposu($string, $search): int|false` + `strposb($string, $search): int|false`  
Return string position of first match, UTF-8 characters or bytes

`strrposu($string, $search): int|false` + `strrposb($string, $search): int|false`  
Return string position of last match, UTF-8 characters or bytes

`substru($string, $start, $length): string` + `substrb($string, $start, $length): string`  
Return part of a string, UTF-8 characters or bytes

`is_string_empty($string): bool`  
Check if string is empty

`is_array_empty($array): bool`  
Check if array is empty

---

Layout file for testing string functions and array functions:

``` html
<?php $this->yellow->layout("header") ?>
<div class="content">
<div class="main" role="main">
<h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
<pre><?php

$string = "For people and machines";
echo strtoloweru($string)."\n";              // for people and machines
echo strtoupperu($string)."\n";              // FOR PEOPLE AND MACHINES

$string = "Text with UTF-8 characters åäö";
echo strlenu($string)."\n";                  // 30
echo strposu($string, "UTF")."\n";           // 10
echo substru($string, -3, 3)."\n";           // åäö

var_dump(is_string_empty(""));               // bool(true)
var_dump(is_string_empty("text"));           // bool(false)
var_dump(is_string_empty("0"));              // bool(false)

var_dump(is_array_empty(array()));           // bool(true)
var_dump(is_array_empty(new ArrayObject())); // bool(true)
var_dump(is_array_empty(array("entry")));    // bool(false)

?></pre>
</div>
</div>
<?php $this->yellow->layout("footer") ?>
```

## Events

A website consists of the core and other extensions. There are various events that inform extensions when a request from the web browser is received, a command is executed or information is updated. You only need to handle the events you are interested in. If you would like to know how events work in detail, you can find the code of the API in file `system/workers/core.php`.

``` box-drawing {aria-hidden=true}
  Request from web browser or command line                   Information is updated
      │                                                                 │
      ▼                                                                 ▼
  onLoad                                                            onLoad  
      │                                                                 │
      ▼                                                                 ▼                                    
  onStartup ─────────────────────────────────────────┐              onStartup
      │                                              │                  │
      ▼                                              │                  │
  onRequest ──────────────────┐                      │                  │
      │                       │                      │                  │
      ▼                       ▼                      ▼                  ▼
  onParseMetaData         onEditContentFile      onCommand          onUpdate
  onParseContentRaw       onEditMediaFile        onCommandHelp      onGenerate
  onParseContentElement   onEditSystemFile           │              onEnumerate
  onParseContentHtml          │                      │              onValidate
  onParsePageLayout           │                      │              onMail
  onParsePageExtra            │                      │              onLog
  onParsePageOutput           │                      │                  │
      │                       │                      │                  │
      ▼                       │                      │                  ▼
  onShutdown ─────────────────┴──────────────────────┘              onShutdown
```

The following types of events are available:

Yellow core events = [notify when a state has changed](#yellow-core-events)  
Yellow parse events = [notify when a page is generated](#yellow-parse-events)  
Yellow edit events = [notify when a file is edited](#yellow-edit-events)  
Yellow command events = [notify when a command is executed](#yellow-command-events)  
Yellow update events = [notify when information is updated](#yellow-update-events)  

### Yellow core events

Yellow core events notify when a state has changed. The following events are available:

`onLoad` `onRequest` `onShutdown` `onStartup`

---

Description of events and arguments:

`onLoad($yellow): void`  
Handle initialisation

`onStartup(): void`  
Handle startup

`onRequest($scheme, $address, $base, $location, $fileName): int`  
Handle request

`onShutdown(): void`  
Handle shutdown

---

Extension file for handling initialisation:

``` php
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.1";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
}
```

### Yellow parse events

Yellow parse events notify when a page is generated. The following events are available:

`onParseContentElement` `onParseContentHtml` `onParseContentRaw` `onParseMetaData` `onParsePageExtra` `onParsePageLayout` `onParsePageOutput`

The following content element types are available:

`inline` = shortcut for inline element  
`block` = shortcut for block element  
`code` = code block element, may contain multiple text lines  
`collapsible` = collapsible block element, may contain multiple text lines  
`general` = general block element, may contain multiple text lines  
`symbol` = symbol for inline element  

---

Description of events and arguments:

`onParseMetaData($page): void`  
Handle page meta data

`onParseContentRaw($page, $text): string`  
Handle page content in raw format

`onParseContentElement($page, $name, $text, $attributes, $type): string|null`  
Handle page content element

`onParseContentHtml($page, $text): string|null`  
Handle page content in HTML format

`onParsePageLayout($page, $name): void`  
Handle page layout

`onParsePageExtra($page, $name): string|null`  
Handle page extra data

`onParsePageOutput($page, $text): string|null`  
Handle page output data

---

Extension file for handling a shortcut:

``` php
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.2";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
    
    // Handle page content element
    public function onParseContentElement($page, $name, $text, $attributes, $type) {
        $output = null;
        if ($name=="example" && $type=="inline") {
            if (is_string_empty($text)) $text = "Hello World";
            $output = "<span class=\"example\">".htmlspecialchars($text)."</span>";
        }
        return $output;
    }
}
```

### Yellow edit events

Yellow edit events notify when a file is edited. The following events are available:

`onEditContentFile` `onEditMediaFile` `onEditSystemFile`

The following content actions are available:

`precreate` = page is created, meta data is not ready yet  
`preedit` = page is edited, meta data is not ready yet  
`create` = page is created  
`edit` = page is edited  
`delete` = page is deleted  
`restore` = page is restored  

---

Description of events and arguments:

`onEditContentFile($page, $action, $email): void`  
Handle content file changes

`onEditMediaFile($file, $action, $email): void`  
Handle media file changes

`onEditSystemFile($file, $action, $email): void`  
Handle system file changes

---

Extension file for handling content file changes:

``` php
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.3";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
    
    // Handle content file changes
    public function onEditContentFile($page, $action, $email) {
        if ($action=="edit" && !$page->isError()) {
            $title = $page->get("title");
            $name = $this->yellow->user->getUser("name", $email);
            $this->yellow->toolbox->log("info", "Edit page by $name");
        }
    }
}
```

### Yellow command events

Yellow command events notify when a command is executed. The following events are available:

`onCommand` `onCommandHelp`

---

Description of events and arguments:

`onCommand($command, $text): int`  
Handle command

`onCommandHelp(): array|string|null`  
Handle command help

---

Extension file for handling a command:

``` php
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.4";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
    
    // Handle command
    public function onCommand($command, $text) {
        $statusCode = 0;
        if ($command=="example") {
            if (is_string_empty($text)) $text = "Command has been handled";
            echo "Yellow $command: $text\n";
            $statusCode = 200;
        }
        return $statusCode;
    }

    // Handle command help
    public function onCommandHelp() {
        return "example [text]";
    }
}
```

### Yellow update events

Yellow update events notify when information is updated. The following events are available:

`onEnumerate` `onGenerate` `onLog` `onMail` `onUpdate` `onValidate`

The following update actions are available:

`clean` = clean up event for all extensions  
`daily` = daily event for all extensions  
`install` = extension is installed  
`uninstall` = extension is uninstalled  
`update` = extension is updated  
`patch` = patch is applied  

The following generate actions are available:

`generate` = static website or static cache is generated  
`check` = static website is generated to check links  

The following enumerate actions are available:

`email` = possible values for an email in user settings  
`language` = possible values for a language in language settings  
`theme` = possible values for a theme in system settings  

---

Description of events and arguments:

`onUpdate($action): void`  
Handle update

`onGenerate($action, $path, $location): int`  
Handle static generation

`onEnumerate($action, $context): array|string|null`  
Handle enumeration

`onValidate($action, $data): string|null`  
Handle validation

`onMail($action, $headers, $message): int`  
Handle email

`onLog($action, $message): int`  
Handle logging

---

Extension file for handling a contact form:

``` php
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.5";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
    
    // Handle validation
    public function onValidate($action, $data) {
        $status = null;
        if ($action=="contact" && $data["senderEmail"]=="spam@montypython.com") {
            $status = "spam";
        }
        return $status;
    }
}
```

## Tools

For developers and designers there are various development tools available at the command line. This allows you, for example, to generate a static website. The available commands depend on extensions installed. Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php` to show available commands.

### Static generator

You can generate a static website at the command line. The static generator makes the entire website in advance, instead of waiting for a file to be requested. Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php generate`, you can optionally add a folder and a location. This will generate a static website in the `public` folder. Upload the static website to your web server and generate a new one when needed. [Learn more about the static generator](https://github.com/annaesvensson/yellow-generate).

### Built-in web server

You can start a web server at the command line. The built-in web server is convenient for developers and designers. This allows you to edit your website on your computer and upload it to your web server later. Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php serve`, you can optionally add a URL. Open a web browser and go to the URL shown. [Learn more about the built-in web server](https://github.com/annaesvensson/yellow-serve).

## Debugging

You can use the debug mode to investigate the cause of a problem. To activate the debug mode on your website open file `system/extensions/yellow-system.ini` and change `CoreDebugMode: 1`. Additional information will be displayed on the screen and in the browser console. Depending on the debug mode, more or less information are shown.

Basic information with the setting `CoreDebugMode: 1`:

```
YellowCore::sendPage Cache-Control: max-age=60
YellowCore::sendPage Content-Type: text/html; charset=utf-8
YellowCore::sendPage Last-Modified: Thu, 9 May 2024 15:43:40 GMT
YellowCore::sendPage file:content/1-en/2-wiki/page.md
YellowCore::sendPage layout:wiki-start theme:stockholm
YellowCore::request status:200 time:19 ms
```

File system information with the setting `CoreDebugMode: 2`:

```
YellowSystem::load file:system/extensions/yellow-system.ini
YellowLanguage::load file:system/extensions/yellow-language.ini
YellowUser::load file:system/extensions/yellow-user.ini
YellowLookup::findFileFromContentLocation /wiki/ -> content/1-en/2-wiki/page.md
YellowContent::scanLocation location:/shared/
YellowLookup::findContentLocationFromFile /shared/page-new-default <- content/1-en/shared/page-new-default.md
```

Very detailed information with the setting `CoreDebugMode: 3`:

```
YellowSystem::load file:system/extensions/yellow-system.ini
YellowSystem::load Sitename:Yellow
YellowSystem::load Author:Webmaster
YellowSystem::load Email:webmaster@example.com
YellowSystem::load From:noreply@example.com
YellowSystem::load Language:en
```

Use `echo "Debug output<br />\n";` or a [similar PHP function](https://www.php.net/manual/en/function.var-dump.php). This way you can show variables on screen. We all do it from time to time. It's super quick and a decent tool for every day work, because you can format the debug output and make it human friendly. When you are working on a new algorithm or with a lot of input data, this allows you to quickly spot anomalies.

Use `$this->yellow->toolbox->log("debug", "Debug output");`. You can write the debug output to the log file. Sometimes this is the better option, because the debug output can interfere with the normal output of the software. When you're working close to protocol level, for example in the middle of generating HTTP response headers, then it's better to keep the debug output separate.

Use a debugger. You are probably used to work with a debugger if you are coming from a programming language like C and C++. You can set break points in your code, the software stops when it reaches a break point and shows the current variables. You can step trough you code, line by line and see what happens. It's super comfortable, once you have a debugger set up.

Did you fix a problem? Fork the relevant repository and send a pull request to the developer. [Help with open tasks](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-task-list.md).
