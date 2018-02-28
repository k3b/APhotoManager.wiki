########

## backlog/some future version ? (not implemented yet)

* [Subproject Metadata](https://github.com/k3b/APhotoManager/projects/1)
	* todo #92: Exif-Edit: Set Tags via "Select from photo with tags"
* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [todo #61](https://github.com/k3b/APhotoManager/issues/61) Move file to path on different mountpoint may be prevented by android-4.4 and up
	* [todo #102](https://github.com/k3b/APhotoManager/issues/102) Mediascanner should also remove items if files in scan-directory where deleted 4 days ago
	* [todo #110](https://github.com/k3b/APhotoManager/issues/110) Copy&Past support for AutoProcessingMode 	
	
## (36) work in progress	
	
* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#110](https://github.com/k3b/APhotoManager/issues/110) AutoProcessingMode Filenamepattern: Copy&Past support
		* Enhancement to #93: After "copy" (to clipboard) in folderpicker or AutoProcessingMode-Editor you can "paste" ".apm-Rule-files" in AutoprocessingEditor.
		* If copy-source directory contains a ".apm-Rule-file" the content of AutoProcessingMode-Editor will be replaced by the content of clipboard-.apm file.
		* If copy-source directory does not contains a ".apm-Rule-file" those current .apm-rule-fields that are empty are updated from the *.jpg files of the clipboard-source directory.
		* All tags from the jpg-s in the clipboard-source directory are added to editor content.
		* Intelligent Filenamepattern update: If the "name-part" of the Filenamepattern will be updated automatically if they contain coldernames:
		* Example: When copying from .../holidays/2016Teneriffe/Hotel/.apm to ../holidays/2018Crete/Camping/.apm the Filenamepattern "{yyyy}Teneriffe-Hotel{001}" will become "{yyyy}Crete-Camping{001}"

## done will be available in next release (36)

* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#111](https://github.com/k3b/APhotoManager/issues/111) AutoProcessingMode Filenamepattern: Popupmenu with foldername based predifined rules
		* Example: When editing .../holidays/2016Teneriffe/Hotel/.apm you can select from popupmenu
			* "2016Teneriffe-Hotel001" and
			* "2016Hotel001"
		* The Date- and Number-rules are those that where used in last ".apm"-edit.
		* The Name-part are based on current folder/parent-folder without the numbers.
	* [#112](https://github.com/k3b/APhotoManager/issues/112) Bugfix AutoProcessingMode Filenamepattern now uses "DatePhotoTaken" instead of  "LastModifiedFileDate"
	
## [0.6.3.180211 (35)](https://github.com/k3b/APhotoManager/releases/tag/v0.6.3.180211) Extended Applocking; Autoprocessingmode for copy/move; Private images

* [Subproject Metadata](https://github.com/k3b/APhotoManager/projects/1)
	* new [#105](https://github.com/k3b/APhotoManager/issues/105) New mode [App protected/pinned(Extended App Pinning)](https://github.com/k3b/APhotoManager/wiki/AppPinning) (aka "Kiosk Mode", "LockTask")
		* Allow to savley hand over your phone to someone else and allow him/her to view only those images that you have chosen before.
		* Appplication pinning is part of the Android operating system to lock the current app so that exiting the app or starting an other app is not permitted while pinning is active. Here is an [android-5  tutorial]( https://www.cnet.com/how-to/ho-to-pin-apps-in-android-5-lollipop/).
		* Advanced pinning means that dangerous app-commands like edit/copy/delete/share/settings and [changing the basefilter](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) are disabled while the app is pinned.
		* usecase: [Filter which photos your customer is allowed to see](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) , enable "appplication pinning(Kiosk Mode)" and hande the android device over to the customer.
	* new [#93](https://github.com/k3b/APhotoManager/issues/93) Folder based [autoprocessing](https://github.com/k3b/AndroFotoFinder/wiki/AutoProcessing) for copy/move photo(s)
		* Example: If you move IMG_20170921_085715.jpg to folder .../holiday/2017Crete/Hotel/ it will be automatically renamed to 201709krete022.jpg and gets tags holiday, greece, krete, hotel if you define a rule for that folder.
		* if a folder name in the folderpicker starts with a leading **"§"** then there is a ".apm" rulefile
		* the command "Edit Photo Autoprocessing" in the folder-long-press-contextmenu in the folderpicker allows you to edit a ".apm" rulefile
		* example: 
			* the folder /sdcard/DCIM/photos/holiday/2017Crete/Hotel has a ".apm" rulefile with these rules
			* filename: [yyyymm]CreteHotel[001]
			* tags: holiday, hotel, greece
			* geo lat/lon: 35.5/23.9
			* title: holyday crete 2017 hotel
		* if you copy/move images to folder /sdcard/DCIM/photos/holiday/2017Crete/Hotel
			* the oldest images (taken in september 2007) will be renamed to 200709CreteHotel001.jpg, the next 200709CreteHotel002.jpg, ...
				* filenames that already follow the naming-rule are not renamed.
			* non empty meta data (tags,geo, description, title, rating, date taken) from ".apm" rulefile will be applied to the images.
				* geo is only applied if the photo does not have geo yet
				* date/time values are relative so you can fix the photo date if you forgot to set camera date
				* title/description starting with "+" will be appended to existing title/description 
	* new[#100](https://github.com/k3b/APhotoManager/issues/100) Mark images as "PRIVATE" and allow filtering include/exclude "PRIVATE". Private Images are hidden from other Gallery-Apps and image pickers by changing media_type to 1001 and fileextension to ".jpg-p".
	* Fix update tags/geo also update lastModified in mediadb (always in format secs since 1970). Else "sort by last modified" does not work.
	* Gallery view: Added sort by (image-)width, (file-)size
* Translations and Translationupdates: 
	* Chinese Simplified (100%) and Chinese Traditional by Liu Feng (pitumaomao)
	* French (100%) by Poussinou and Tuuux
	* Hindi by jznsamuel (jasonsamuel88)
	* Indonesian by riesky and isaideureka
	* Japanese (100%) by naofum
	* Spanish (100%) by Dani Certad (daniconejito)
	* German (100%) and English (100%)
			
## [0.6.2.171126 (34)](https://github.com/k3b/APhotoManager/releases/tag/v0.6.2.171114) bugfix for v0.6.2.171114

* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#106 Hotfix : app crash in "Set Tags" (introduced in 0.6.2.171114 (33))](https://github.com/k3b/APhotoManager/issues/103)
	* [#103 Bugfix:on non-root android-5.0ff cannot select destinationdir for copy/move/mediascanner](https://github.com/k3b/APhotoManager/issues/103) 
	* [#21 language translations](https://github.com/k3b/APhotoManager/issues/21) translations via crowdin.com / stringlate: 
		* New: Indonesian by "isaideureka". 
		* Updated: Japanese by "naofum",Dutch by ookikgavertalen.

## 0.6.2.171114 (33)

* Do not use. Contains bug. Use 0.6.2.171126 (34) instead

## [v0.6.1.170816 (32)](https://github.com/k3b/APhotoManager/releases/tag/v0.6.1.170816)  

* [#96:](https://github.com/k3b/APhotoManager/issues/96) fixed possible app crash on android-7.1 
* [#83](https://github.com/k3b/APhotoManager/issues/83) Thumbnails are huge (i.e. 1gb for thumbnails) 
	* limited to 50Megabyte or 1024 entries with minimal performance penelty
	* Rename the foldername in the settings if the cache is already bigger than this limit please. This will delete and recreate the cache. 
* #21: added missing arabic translations with placeholders.
		
## [v0.6.1.170803 (31)](https://github.com/k3b/APhotoManager/releases/tag/v0.6.1.170803)  

* [Subproject Metadata](https://github.com/k3b/APhotoManager/projects/1)
	* [#87 Edit Exif](https://github.com/k3b/APhotoManager/issues/87)
	* Added processing support for Tags(keywords), Gps, Title, Descrtiption, Rating in jpg-exif and xmp-sidecar [#79](https://github.com/k3b/APhotoManager/issues/79) [#88](https://github.com/k3b/APhotoManager/issues/88) [#91](https://github.com/k3b/APhotoManager/issues/91) [#89](https://github.com/k3b/APhotoManager/issues/89) [#90](https://github.com/k3b/APhotoManager/issues/90)
	* new [Settings View](https://github.com/k3b/APhotoManager/wiki/settings)/Edit/ **Write changes to** : 
		* jpg and xmp (Create xmp if not found)
		* jpg (and xmp if exists)
		* jpg file only
		* xmp file only
	* [#84](https://github.com/k3b/APhotoManager/issues/84) : [Settings View](https://github.com/k3b/APhotoManager/wiki/settings)/Edit/ **xmp sidecar file name long or short** for Digikam compatibility:
		* [X] checked means use **long** format **"file.jpg.xmp"** (new in Version 0.6.1)
			* the photo file /path/to/file.jpg will use the sidecar file /path/to/file.jpg.xmp
			* use this setting if you use the pc software [digikam](https://www.digikam.org/) to mange your photos
		* [ ] not checked means use **short** format **"file.xmp"** (was hardcoded in Version 0.6.0 and before)
			* the photo file /path/to/file.jpg will use the sidecar file /path/to/file.xmp 
	* new [Settings View](https://github.com/k3b/APhotoManager/wiki/settings)/Diagnostics/**LogCat jpg+xmp metadata**: 
		* If enabled: Writes infos about reading/writing metadata of jpg/xmp to logcat.
	* [#70](https://github.com/k3b/APhotoManager/issues/70) : Optional [Context Display/Button in Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View#context): 
		* Shows additional text that relates to last menucommand and a button to execute the command again. Examples
			* if you called the menu command "Set geo" the context text will show latitude, longitude of the image and the context button will open the "Set geo" command.
			* if you called the menu command "Set tags" the context text will show tags of the image and the context button will open the "Set tags" command.
			* if you called the menu command "Rename" the context text will show file path of the image and the context button will open the "Rename" command.
			* if you called the menu command "Details" the context text will show image-id, file path, lat/lon, tags, title, description, rating of the image and the context button will open the "Details" command.
		* If you know SQL and the properties file format you can define context specific sql-expressions for the context text using a text editor.
* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* In the [Settings View](https://github.com/k3b/APhotoManager/wiki/settings) the options are now grouped (rearanged) 
	* Fixed: [#82](https://github.com/k3b/APhotoManager/issues/82) : Too many pictures listed (not only subdirectories)
	* Fixed: Settings: set thumbnail folder was not working until v0.6.0
	* [#21 language translations](https://github.com/k3b/APhotoManager/issues/21) translations via crowdin.com / stringlate: 
	  * Chineese (zh-CN traditional and zh-TW simplified) by Liu Feng (pitumaomao) completed (new),
	  * Turkish by "srkn" completed, 
	  * Japanese by "naofum" completed,
	  * German and English by "k3b" completed,
	* Fixed: gallery-multi-select: show-in-map => show-in-new-gallery: removed filter "no-geo" from blue markers

---  

## [v0.6.0.170502 (30) Tag support](https://github.com/k3b/APhotoManager/releases/tag/v0.6.0.170502) available in [F-Droid app store](https://f-droid.org) since 2017-05-07)

* [Subproject Metadata](https://github.com/k3b/APhotoManager/projects/1)
	* [#25](https://github.com/k3b/APhotoManager/issues/25) add [tag support](https://github.com/k3b/APhotoManager/wiki/Tags) to [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View), [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View), [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View)
	  * added Tag-s parameter to [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View)
	  * moved menu comands "Show in map" and "Show in new Gallery" into the "More ..." menu to make room for new "Tag commands"
	  * added menu **Set Tags** to add/remove tags to one or more selected images
	  * implementation detail: using content:file instead of content:image uri-s
	  * [#77 Bugfix: Does not write "no Tags" to Media Database](https://github.com/k3b/APhotoManager/issues/77)
	* Added docs how to [sync meta data between android and pc](https://github.com/k3b/APhotoManager/wiki/sync).
* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#76](https://github.com/k3b/APhotoManager/issues/76) : Improve Pick Geo from Photo: Userdefined Bookmark filter which photos to show
	* reduced apk-size from 1.7MB to 1.1MB by removing unused library code ("proguard").
	* minor bugfixes 
		* reset query to default if sql in bookmark-load-data is not ok
		* DirPicker/DatePicker hide video-only and other non-image picker items
	* Bugfix: [#81](https://github.com/k3b/APhotoManager/issues/81) GeoMap does not show photo locations anymore. Crash when clicking into the map
	* Bugfix: The [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) remembers it-s last used lat/lon/zoomlevel which will be restored when it is opened again.
	* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) Improvement: Select one or more images in map automatically change visible area (lat/lon/zoomlevel) so that all image positions are visible.
	* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) added to contextmenu: Show in new gallery/detailview
	* [#21 additional language](https://github.com/k3b/APhotoManager/issues/21) translations via crowdin.com: 
	  * russian by "divizdev". 
	  * Turkish by "erdenerr", 
	  * arabic by medowill
	  * Updates:  
		* Japanese by "naofum"
		* Portuguese(Brasilian) by Nana13, 
		* Italian by random_r, 
		* French by Tuuux
	* [Settings View](https://github.com/k3b/APhotoManager/wiki/settings):  Added menu to **Translate** "A Photo Manager" to other languages using the [Stringlate app](https://github.com/LonamiWebs/Stringlate/). Option to automatically Install Stringlate from [F-Droid app store](https://f-droid.org) if not found.

### **Note:** please ignore older v0.6.0.xxxxx versions 

v0.6.0.170309 (25), v0.6.0.170315 (26), v0.6.0.170402 (27), v0.6.0.170404 (28), v0.6.0.170421 (29) 
these are failed atempts to make the next version available in F-Droid appstore

## [v0.5.5.161220 (24) Image Picker](https://github.com/k3b/APhotoManager/releases/tag/v0.5.5.161220) available in [F-Droid app store](https://f-droid.org) since 2016-12-21

* [#7](https://github.com/k3b/APhotoManager/issues/7) Implement picker via gallery with ACTION_GET_CONTENT / ACTION_PICK
  * you can use APhotoManager as an image picker
  * **Set Geo**: beside picking picking the pos from a map you can also **Pick Geo from Photo**. 
* fix: pick geo via map with no initial value: use last used value as default for current
* Exif-Details-View: sorted, more attributes, xmp-sidecarfile-attributes.
* [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) Hidden Folders are now displayed as "[...]" 
* [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) Hidden Folders that can be unhidden by media scanner are now displayed as "*[...]" 
* [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) added to contextmenu **Hide Images**: Make all images below this folder invisible 
* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) contextmenu **Start Media Scanner**: removes ".nomedia" file to allow "unhide" from "*[...]" folder

## [v0.5.4.161112 (23) Bugfixes](https://github.com/k3b/APhotoManager/releases/tag/v0.5.4.161112) available in [F-Droid app store](https://f-droid.org) since november 2016

* Minor improvement in [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View): 
  * Actionbar icons for cancel/clear/ok instead of pushbuttons that are hidden, when Soft-Keyboard pop-s up
  * Path-field: automatic adding sql wildcard "%" if path does not contain path delimiter "/" or wildcard "%"
* Bugfix: Missing clipboard cut/copy support for some edit fields on small screen
* Bugfix [#71](https://github.com/k3b/APhotoManager/issues/71) : Nullpointer exception on image details of whatsapp photo
* Bugfix [#73](https://github.com/k3b/APhotoManager/issues/73) : Fix Settings NumberFormatException
* Bugfix delete multible sometimes did not work anymore

## [0.5.3.160927 (21)](https://github.com/k3b/APhotoManager/releases/tag/v0.5.3.160927) available in [F-Droid app store](https://f-droid.org) since 2016-09-28

* [#64](https://github.com/k3b/APhotoManager/issues/64) : Image edit whithout app choser. After image edit rescan file
* [#60](https://github.com/k3b/APhotoManager/issues/60) Add support for org.mapsforge offline maps
* [#62](https://github.com/k3b/APhotoManager/issues/62) Added support to display *.gpx and *.kml files as blue markers with popupBubble in map
* [#63](https://github.com/k3b/APhotoManager/issues/63) contextmenu **"Show Photo(s)"** in [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) and [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) opens [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View).
* [#21 additional languages](https://github.com/k3b/APhotoManager/issues/21) translations via crowdin.com: polish translation by "Maselkowicz". Updates:  Italian by "random_r", Japanese by "naofum",Dutch by keunes
* [#58](https://github.com/k3b/APhotoManager/issues/58) Open APhotoManager-s APhotoMap when some app wants to open online map like https://maps.google.com/
* fix: removed unneeded permissions ACCESS_FINE_LOCATION&ACCESS_COARSE_LOCATION inherited from a lib
* [#59](https://github.com/k3b/APhotoManager/issues/59) upgrade to osmdroid-5.4 that solves Flickering markers when moving map viewport.

see also https://github.com/k3b/APhotoManager/milestone/10

## [0.5.2.160726 (19)](https://github.com/k3b/APhotoManager/releases/tag/v0.5.2.160726) available in [F-Droid app store](https://f-droid.org) since 2016-07-29

* fixed compatibility issues with android 4.0 (version 14 and 15)
* [#55](https://github.com/k3b/APhotoManager/issues/55) fixed orientation problem in imageview
* updated lib PhotoView to com.github.k3b:PhotoView:v1.2.6.k3b-5-SNAPSHOT

## [v0.5.1.160712 (18)](https://github.com/k3b/APhotoManager/releases/tag/v0.5.1.160712)  available in [F-Droid app store](https://f-droid.org) since 2016-07-13

* [#21](https://github.com/k3b/APhotoManager/issues/21) updated missing italian and japanese translations via crowdwin by "random_r" and "naofum".
* [#54](https://github.com/k3b/APhotoManager/issues/54) replaced android-s mediaDB-thumbnails with Sergey Tarasevich's  Android-Universal-Image-Loader https://github.com/nostra13/Android-Universal-Image-Loader
	* [Settings View](https://github.com/k3b/APhotoManager/wiki/settings):  **Thumbnail folder** defines the filesystem's directory where precalculated-mini-images (thumbnails) are stored and loaded from.
* [#53](https://github.com/k3b/APhotoManager/issues/53) performance/quality/thumbnail optimisation for [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) (improving [#10](https://github.com/k3b/APhotoManager/issues/10) and [#39](https://github.com/k3b/APhotoManager/issues/39))
	* There is a new setting **Big photo width/height** optimisation for [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) 
	* Loading [#10 high resolution photos](https://github.com/k3b/APhotoManager/issues/10) into [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) may need up to 1,5 seconds thus preventing fast swiping through the images.
	* APhotoManager can load precalculated downscaled mini-versions (a. k. a. thumbnails) which is much faster (< 0.1 seconds) so swiping is possible again.
	* If the photo is bigger than **Big-photo-width-height-value** then it uses thumbnails to allow fast swiping.
	* Thumbnails means memoryefficient, fast, but lower-quality.
	* As soon as you zoom the full resolution image is loaded.
	
## [v0.5.0.160629](https://github.com/k3b/APhotoManager/releases/tag/v0.5.0.160629)  available in [F-Droid app store](https://f-droid.org) since 20160701

* folder-context-menu "Details" with statistics about images/thumbnails
* Fixed [#52](https://github.com/k3b/APhotoManager/issues/52) create submenue "more ..."	
* Fixed [#36](https://github.com/k3b/APhotoManager/issues/36) special mediadb and local handling of ".nomedia" in folders
* Fixed minor bug [#34 Filter in "new gallery instance" sometimes not editable when opend from imageview](https://github.com/k3b/APhotoManager/issues/34)
* Fixed [#44 empty copyTo/moveTo dir picker after navigating picker to root-directory](https://github.com/k3b/APhotoManager/issues/44)
* [#21 additional languages](https://github.com/k3b/APhotoManager/issues/21) added translations: italian  by "random_r" and dutch by keunes.
* added [#38](https://github.com/k3b/APhotoManager/issues/38) Add Menu-item "view in external geo app" for [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) and [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map)
* added Crash/Debug support: Datetime as part of the crash-log-filename i.e. /mnt/sdcard/copy/log/androFotofinder.logcat-20160509-195217.txt
* added [#37](https://github.com/k3b/APhotoManager/issues/37) APhotoManager as gallery-replacement for OpenCamera http://opencamera.sourceforge.net
* added status images to english homepage for translations [![Crowdin](https://d322cqt584bo4o.cloudfront.net/androFotoFinder/localized.svg)](https://crowdin.com/project/androFotoFinder) and travis-build (branch FDroid ![](https://travis-ci.org/k3b/APhotoManager.svg?branch=FDroid)) and (branch master ![](https://travis-ci.org/k3b/APhotoManager.svg?branch=master))
* added copy/move/delete/rename support for non-jpg images
* updated PhotoViewer to newest version

## [v0.4.6.160304](https://github.com/k3b/APhotoManager/releases/tag/v0.4.6.160304) available in [F-Droid app store](https://f-droid.org) since 20160306

* Added [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) menu "Show in new Gallery": opens a new [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) that is prefiltered by the image view sort/filter context. If the [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) has been opend from an external app the sort/filter context is the current folder of the image.
* Fixed [#22 Update "Show in map" menu](https://github.com/k3b/APhotoManager/issues/22) for [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) is only visible if current image has geo infos.
* Fixed [#33 Android-6 Media Scanner Fixes eleminate npe and duplicate db entries because auf dir-symlinks. Only non-smylink-images are strored in DB](https://github.com/k3b/APhotoManager/issues/33)
* Fixed added support to INTENT-ACTION-VIEW with "content:" uri if mime is image
* Upgrade lib osmdroid-android from 4.3 to 5.1

## [v0.4.5.160221](https://github.com/k3b/APhotoManager/issues?q=milestone%3Av0.4.5.160221)  available in [F-Droid app store](https://f-droid.org)  since 20160222

* #32 #18 bugfix: Android5 copy photo failed. Directory picker should only show folders that are not write protected for photo copy/move
* More Debug support: Settings Dialog allows to clear current LogCat or write current LogCat to file without having a fatal error (Exception). File Operations erros are writen to logCat.	
* Online Help: renamed git repository/wiki url from "AndroFotoFinder" to "APhotoManager"
* [#21 additional languages](https://github.com/k3b/APhotoManager/issues/21)
	* Romanian by mironeasav

## [v0.4.4.160117](https://github.com/k3b/APhotoManager/issues?q=milestone%3Av0.4.4.160117)  available in [F-Droid app store](https://f-droid.org)  since 20160119
* *NOT IMPLEMENTED* [#26 option slow-hiqh-quality-detail vs fast-lowRes](https://github.com/k3b/APhotoManager/issues/26): android 5.1: does not support Thumbnails.getThumbnail(...,MediaStore.Images.Thumbnails.FULL_SCREEN_KIND,...) :-(
* [#29 SetGeo also sets "exif-date photo taken" when there was no exif before](https://github.com/k3b/APhotoManager/issues/29)
* [#24 Prevent sleepmode while slideshow is active](https://github.com/k3b/APhotoManager/issues/24)
* [#21 additional languages](https://github.com/k3b/APhotoManager/issues/21)
	* Settings dialog allows to set gui language
	* English by k3b, v133 and mary-kate
	* German by k3b and v133
	* Japanese by naofum
	* French by Tuuux
	
## [v0.4.3.151201](https://github.com/k3b/APhotoManager/issues?q=milestone%3Av0.4.3.151201)  available in [F-Droid app store](https://f-droid.org)  since 2015-12-01

* [#22 Added "Show in map" action](https://github.com/k3b/APhotoManager/issues/22) to [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) and [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) to show the current or selected images in the [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map)
* [#23 Set Geo with picker history](https://github.com/k3b/APhotoManager/issues/23)
	* The previous geo-picks for "Set Geo" are shown as blue markers if you select the geo from a map.
* [#17: Image View auto-hide Actionbar](https://github.com/k3b/APhotoManager/issues/17).
* [#20 Add german translations](https://github.com/k3b/APhotoManager/issues/20)
	* Registered app for online crowd translation service [Crowdin Project](https://crowdin.com/project/AndroFotoFinder)
* [#19 Add Settings dialog](https://github.com/k3b/APhotoManager/issues/19)
    * Added More debug support for 3rd party libs

## [v0.4.2.151105](https://github.com/k3b/APhotoManager/issues?q=milestone%3Av0.4.2.151105) available in [F-Droid app store](https://f-droid.org)  since 2015-11-07

* after app crash the errorlog (logcat) is written to /mnt/sdcard/copy/log/APhotoManager.logcat*.txt
* renamed from "a Foto Finder" to "a Photo Manager" to avoid naming collision with other names.
* added [Bookmark](https://github.com/k3b/APhotoManager/wiki/Bookmarks) support in [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) and [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View).
* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) :
	* added menu
		* Load [Bookmark](https://github.com/k3b/APhotoManager/wiki/Bookmarks) from ...
		* Details to show current sql 
		* Start Media Scanner
* [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) : 
	* new menu command slideshow: showing next image every 1.5 seconds.
	* [#10 Faster swiping through high resolution images](https://github.com/k3b/APhotoManager/issues/10)
		* initially the view is loaded with low res image. on first zoom it is reloaded with maximum resolution.
	* Improved scaling of big images
	* if image exists but is not in media database restart media scanner for containing folder
		* automatic removal of duplicate images from media db
	* details: added mediaDb-field-values and current sql in addition to the exif-infos
	* Bugfix [#13 Swiping](https://github.com/k3b/APhotoManager/issues/13) : Sometimes the app jumps back
	* Fixed Send via bluetooth 
* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) :
	* menu to open [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View)
		* purpose: Filter the photos that are visible in the map.
		* if [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) is opened without [intent-extra-de.k3b.extra.FILTER parameter](https://github.com/k3b/APhotoManager/wiki/intentapi#filter) the map is opend with the last used filter.
	* improved menu "zoom to fit"
	* [Intent API](https://github.com/k3b/APhotoManager/wiki/intentapi): support for [de.k3b.extra.FILTER string](https://github.com/k3b/APhotoManager/wiki/intentapi#filter)
	* Bugfix: Map-Contextmenu popup-position at marker.
* [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View) :
	* "Save [Bookmark](https://github.com/k3b/APhotoManager/wiki/Bookmarks) as" and "Load [Bookmark](https://github.com/k3b/APhotoManager/wiki/Bookmarks) from" menu of current filter as query file in /storage/sdcard0/databases/sql/*.query
	* Long-pressing in "Load [Bookmark](https://github.com/k3b/APhotoManager/wiki/Bookmarks) from" opens a contextmenu to edit, rename, delete a bookmarkfile.
* [Folder- or Date-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker):  
	* long-tapping-folder-contextmenu "Show in new Gallery" opens a new prefiltered [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View)
	* [#11](https://github.com/k3b/APhotoManager/issues/11) Folder name in bold and counts in non-bold.
* [Intent API](https://github.com/k3b/APhotoManager/wiki/intentapi): intent VIEW mime="image/*" + data=file:xxx or android.intent.extra.STREAM=file:xxx
    * de.k3b.extra.SQL is now in human readable string format (Same format as [Bookmark](https://github.com/k3b/APhotoManager/wiki/Bookmarks) or .query file.
	* [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) if xxx is an existing image file. 
	* else [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) where xxx is used as a path filter
* [#16 Media scanner for android below 4.4](https://github.com/k3b/APhotoManager/issues/16)
	* Move and Rename is blocked while Media Scanner is active to avoid conflicts/inconsistent data.
* Technical changes
	* Reimplemented database queries with Cursorloader(Manager)
	* improved own media scanner so images can be rescanned after fileoperations in android 4.3 and before
	
## [v0.4.1.150911](https://github.com/k3b/APhotoManager/issues?q=milestone%3Av0.4.1) available in [F-Droid app store](https://f-droid.org) since 2015-09-12

* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) :
	* [Selection](https://github.com/k3b/APhotoManager/wiki/Gallery-View#Multiselection): add/remove [all visible](https://github.com/k3b/APhotoManager/wiki/Gallery-View#CurrentSet)
	* [#4 set geo: modify photo-s gps-location using a map view](https://github.com/k3b/APhotoManager/issues/4)
* [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) : 
	* [#2 Share/Edit](https://github.com/k3b/APhotoManager/issues/2)/Rename/Delete/Copy/Move
	* Open [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) when [#3 clicking a photo file in a filemanager](https://github.com/k3b/APhotoManager/issues/3) or in android-s "gallery-send menu"
	* [#4 set geo: modify photo-s gps-location using a map view](https://github.com/k3b/APhotoManager/issues/4)
* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map) : 
	* [#5 Show selected items as blue markers in map](https://github.com/k3b/APhotoManager/issues/5)
	* [#6 Implemented a geo-picker](https://github.com/k3b/APhotoManager/issues/6) that can be used by other apps via the [Intent API](https://github.com/k3b/APhotoManager/wiki/intentapi)
	* current selected photo is visible as red marker
	* long tap on marker opens context menu 
		* to open a new gallery instance filtering the area of the current marker.
		* to zoom to fit the area of the current marker.
* [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View) :
	* New filter option : only photos with no geo infos.
* App can be installed on SD-Card

## [v0.4.0.150816](https://github.com/k3b/APhotoManager/releases/tag/v0.4.0.150816)  available in [F-Droid app store](https://f-droid.org) since 2015-08-18

* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) : Implemented [#1 Multi selection and share/send image](https://github.com/k3b/APhotoManager/issues/1)
* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) in multi selection mode : Implemented Delete/Copy/Move/CreateFolder/Write-Log

## [v0.3.4.150728](https://github.com/k3b/APhotoManager/releases/tag/v0.3.4.150728)  available in [F-Droid app store](https://f-droid.org) since 2015-08-01

* Initial public release on FDroid

See also

* [Release notes](https://github.com/k3b/APhotoManager/releases)