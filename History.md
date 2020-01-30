# History (changelog)

See also [older History before 2018](History-2017)

## backlog/some future version ? (not implemented yet)

* [Subproject Metadata](https://github.com/k3b/APhotoManager/projects/1)
	* todo #92: Exif-Edit: Set Tags via "Select from photo with tags"
* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [todo #61](https://github.com/k3b/APhotoManager/issues/61) Move file to path on different mountpoint may be prevented by android-4.4 and up
	* [todo #102](https://github.com/k3b/APhotoManager/issues/102) Mediascanner should also remove items if files in scan-directory where deleted

* #162 In the settings under "Theme" you can change the app-s look and feel: dark background with white text or vice versa.
* #153 Multi-Select Rename with autoporcessing rules (Partial implementation currently suspended/disabled
* #155 Android10-incomatibility 
  * Partial implementation currently suspended/disabled
  * You currentl cannot install the app on Android10(api29) or newer: maxSdkVersion=28
* ImageDetail+menu"show in new gallery" will open a gallery where only images of the same folder but not form subfolders can be seen  
  

##

*
	
## [v0.8.0.191021 (44) ](https://github.com/k3b/APhotoManager/releases/tag/v0.8.0.191021) 

* #108 new: Incremental Backup of Photos to a Zip File
* #129 Bugfix: Show images with wrong rotation (Exif-Orientation-Flag)
* #152 Bugfix: Tag-Picker-ShowInNew set wrong tag filter parameters
* The [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View) shows additional filter parameters if loaded from a [virtual album file '*.album'](Bookmarks)
* Translation updates: de, ja, nl, ru
	
## 0.7.5.190916 (43)    Drill Down Search via Picker context-show-in-new

* #147: picker-contextmenu: Drill Down Search via Picker context-show-in-new
* show-Details dialog displays quantity and total megabytes of current selected photos
* Improved crash log file androFotofinder.logcat-xxxxxx.txt
* Translation updates: pt-BR
* #145: fixed potential memory leaks in AsyncTask

## 0.7.4.190801 (42)    hotfix to reallow openstreetmap online map download
	
## 0.7.3.190424 (41)

* [#133](https://github.com/k3b/APhotoManager/issues/133): Additional [filtercriteria](https://github.com/k3b/APhotoManager/wiki/Filter-View) date-last-modified from ... to
* [#132](https://github.com/k3b/APhotoManager/issues/132) Long press on Exif-Picker butten in [Autoprocessing-Editor](https://github.com/k3b/APhotoManager/wiki/AutoProcessing): get lat/lon/description/tags from selected photos
* [#135](https://github.com/k3b/APhotoManager/issues/135): added support for mapsforge offline maps "v5 format"
* [#21](https://github.com/k3b/APhotoManager/issues/21): Translation updates ja, nl, ru, pt-br, uk
* Bugfix infer DateTimeTaken from exif-TAG_DATETIME if not available in exif-TAG_DATETIME_ORIGINAL
* Bugfix: A Photo Manger is now listed as provider for "getContent" for photos
* [#139](https://github.com/k3b/APhotoManager/issues/139): Bugfix crash after screenrotation in rename


## 0.7.2.181027 (40)

* [#129](https://github.com/k3b/APhotoManager/issues/129): some images where shown with wrong orientation
* Fixed: Could not start media scanner from gallery menu

* [#128](https://github.com/k3b/APhotoManager/issues/128): Folderpicker: animated pathbar makes it discoverable. stop animation once the pathbar is touched
* updated russian translations.

## 0.7.1.180830 (39)

* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#127](https://github.com/k3b/APhotoManager/issues/127) : v0.7.0 show in new gallery/show photos/show in map does not work any more
	* [#21 Translation Updates](https://github.com/k3b/APhotoManager/issues/21): ru,uk.  (8 = 100%, 5 > 90%, 5 < 65%)

## 0.7.0.180823 (38)

* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#117](https://github.com/k3b/APhotoManager/issues/117) New Logo/Icons for APhotoManager by Md Nazmul Hasan. 
	* [#115](https://github.com/k3b/APhotoManager/issues/115) 
		* [Virtual Albums](Bookmarks) in [Directory Tree](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) (Improved [Bookmarks](Bookmarks))
		* ".album" files: edit with [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View); open with [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) and [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/Geographic-Map). 
	* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/Geographic-Map) 
		* added optional path/date/tag-filter (phone: menu; tablet: toolbar)
		* Fixed bug: (introduced in version 0.6.4:) Zoombar and Zoom-to-fit now works with zoomfactor > 19. 
		* Fixed bug: now correctly zooms to initial position: when used as show-in-map or gpx-file-viewer or as external geo- or area-picker.
	* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View)
		* [#113](https://github.com/k3b/APhotoManager/issues/113) Added search bar to fast find photos by text contained in tag, title, description, path.
		* In Gallery-View: Added gobal menu "Filter by Date".
	* [Filter-View](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View#Find-Field)
		* [#113](https://github.com/k3b/APhotoManager/issues/113) In [field "Find"](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View#Find-Field) allow to search for subexpressions seperated by " " 
			* Example if you enter Find="crete friday" you may find a photo that has tag="crete" and description="We arrived friday evening" (which contains "friday). "crete" and "friday" are sub-expressions seperated by " ".
	* date picker:
		* optional additional hirarchy level "decade" (10 years). 
			* Example "2000*" means between 2000..2009, "2010*" means between 2010..2019, ....
	* [#118](https://github.com/k3b/APhotoManager/issues/118)  Fix: Open image via filemanager with app specific content urls (i.e. OI File Manager)		
	* [#21 Translation Updates](https://github.com/k3b/APhotoManager/issues/21): ar,de,en,es,fr,it,ja,ru,tr,zh-CN.  (7 = 100%, 5 > 90%, 5 < 65%)
	
## [0.6.4.180321 (37)](https://github.com/k3b/APhotoManager/releases/tag/v0.6.4.180321) More Autoprocessing, Folder Remame, Lib Update, Hotfix for v0.6.4.180314 (36)

* [Subproject Maintenance](https://github.com/k3b/APhotoManager/projects/2)
	* [#116](https://github.com/k3b/APhotoManager/issues/116) Hotfix repairing crash in v0.6.4.180314
	* [#112](https://github.com/k3b/APhotoManager/issues/112) Bugfix AutoProcessingMode Filenamepattern now uses "DatePhotoTaken" instead of  "LastModifiedFileDate"
	* [#111](https://github.com/k3b/APhotoManager/issues/111) AutoProcessingMode Filenamepattern: Popupmenu with foldername based predifined rules
		* Example: When editing .../holidays/2016Teneriffe/Hotel/.apm you can select from popupmenu
			* "2016Teneriffe-Hotel001" and
			* "2016Hotel001"
		* The Date- and Number-rules are those that where used in last ".apm"-edit.
		* The Name-part are based on current folder/parent-folder without the numbers.
	* [#110](https://github.com/k3b/APhotoManager/issues/110) AutoProcessingMode Filenamepattern: Copy&Past support
		* Enhancement to #93: After "copy" (to clipboard) in folderpicker or AutoProcessingMode-Editor you can "paste" ".apm-Rule-files" in AutoprocessingEditor.
		* If copy-source directory contains a ".apm-Rule-file" the content of AutoProcessingMode-Editor will be replaced by the content of clipboard-.apm file.
		* Intelligent Filenamepattern update: The "name-part" of the Filenamepattern will be updated automatically if it contains foldernames:
		* Example: When copying from .../holidays/2016Teneriffe/Hotel/.apm to ../holidays/2018Crete/Camping/.apm the Filenamepattern "{yyyy}Teneriffe-Hotel{001}" will become "{yyyy}Crete-Camping{001}"
	* [#99](https://github.com/k3b/APhotoManager/issues/99) add contextmenu "open in filemanager" in dir-picker and imagedetailview: 
	  * only available if at least one filemanager is installed that supports ACTION_VIEW with mime either "resource/folder" or "vnd.android.document/directory".
	  * (i.e. Simple filemanager)
	* [#114](https://github.com/k3b/APhotoManager/issues/114) Rename Folder (in Dir-Picker)
		sql update file set path = newBegin + substing(path, begin+len) where path like newBegin+'%'
			    public static final String SQL_EXPR_FOLDER = "substr(" + SQL_COL_PATH + ",1,length(" + SQL_COL_PATH + ") - length(" + MediaStore.Images.Media.DISPLAY_NAME + "))";
	* Updated libraries for OsmDroid and Mapsforge

## v0.6.4.180314 (36) Do not use. Use 0.6.4.180321 (37) instead
	
## [0.6.3.180211 (35)](https://github.com/k3b/APhotoManager/releases/tag/v0.6.3.180211) Extended Applocking; Autoprocessingmode for copy/move; Private images

* [Subproject Metadata](https://github.com/k3b/APhotoManager/projects/1)
	* new [#105](https://github.com/k3b/APhotoManager/issues/105) New mode [App protected/pinned(Extended App Pinning)](https://github.com/k3b/APhotoManager/wiki/AppPinning) (aka "Kiosk Mode", "LockTask")
		* Allow to savley hand over your phone to someone else and allow him/her to view only those images that you have chosen before.
		* Appplication pinning is part of the Android operating system to lock the current app so that exiting the app or starting an other app is not permitted while pinning is active. Here is an [android-5  tutorial]( https://www.cnet.com/how-to/ho-to-pin-apps-in-android-5-lollipop/).
		* Advanced pinning means that dangerous app-commands like edit/copy/delete/share/settings and [changing the basefilter](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) are disabled while the app is pinned.
		* usecase: [Filter which photos your customer is allowed to see](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) , enable "appplication pinning(Kiosk Mode)" and hande the android device over to the customer.
	* new [#93](https://github.com/k3b/APhotoManager/issues/93) Folder based [autoprocessing](https://github.com/k3b/AndroFotoFinder/wiki/AutoProcessing) for copy/move photo(s)
		* Example: If you move IMG_20170921_085715.jpg to folder .../holiday/2017Crete/Hotel/ it will be automatically renamed to 201709krete022.jpg and gets tags holiday, greece, krete, hotel if you define a rule for that folder.
		* if a folder name in the folderpicker starts with a leading **&sect;** then there is a ".apm" rulefile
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
			

See also

* [older History before 2018](History-2017)
* [Release notes](https://github.com/k3b/APhotoManager/releases)