The [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) of the android app ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki) 
shows several miniatur images of the [current photos](Gallery-View#CurrentSet).
From here you can [view an image](Image-View) or enter [Multiselction mode](Gallery-View#Multiselection) to process
one or more images (copy, delete, send, set-Geo, ...)

You can reach the [Gallery-View](Gallery-View) via

* opening from android-s app manager
* the [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map)'s contextmenu by long tapping a marker and selecting menu "Show in new Gallery".
* the [Folder- or Date-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker)'s contextmenu by long tapping a folder and selecting menu "Show in new Gallery".
* the [Image-View](Image-View)'s menu "Show in new Gallery"
* the "location picker" in the [Filter-View](Filter-View) (gallery as "Pick Geo from Photo.
* from any filemanager when opening a [virtual album file '*.album'](Bookmarks).
* from any app that support [PICK intents with "geo:"- uris](https://github.com/k3b/APhotoManager/wiki/intentapi)  (gallery as "Pick Geo from Photo")
* from any app that wants to pick image [PICK/GET_CONTENT intents with mimeType="image/ *"- uris](https://github.com/k3b/APhotoManager/wiki/intentapi) (gallery as "Pick Photo")

Note: [Gallery-View](Gallery-View) is started with the [last used filter-settings](Gallery-View#CurrentSet) if it was started without [intent-extra-de.k3b.extra.FILTER parameter](intentapi#filter) and without [de.k3b.extra.SQL string string](intentapi#EXTRA_SQL).

Note: While [Extended App Pinning)](https://github.com/k3b/APhotoManager/wiki/AppPinning) is active potentially harmfull operations (copy/move/delete/edit/change Basefilter/...) are not available  

The [Gallery-View](Gallery-View) show photos in a scrollable view:

* If you swipe up or down you will see more photos.
* If you tap on a photo it will be opend in the [Image-View](Image-View).
* If you long-tap on a photo the app enters [multi selection mode](Gallery-View#Multiselection)
* The Symbol(s) in the actionbar and the menu item(s)
    * ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_unchecked.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_filter.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_map.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png)
    * define which photos you want to see (see [Current Visible Photos](Gallery-View#CurrentSet) below).
	* Allows you to load (or manage) a [Virtual Album/Bookmark](Bookmarks) file.

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Gallery.png)


## <a name='CurrentSet'>Current Visible Photos</a>

The [Gallery-View](Gallery-View) show the photos of the device which are _current visible_.

This visibility is either the result of

* Base-Search-Fiter + Searchbar ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_filter.png) + Sorter or (New in Version 0.7.0)
* Base-Search-Fiter + current Folder ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) + Sorter or
* Base-Search-Fiter + current Geo Area ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_map.png) + Sorter
* Base-Search-Fiter + current DateRange ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_date.png) + Sorter
* Base-Search-Fiter + current Tags ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png) + Sorter
* or shows the selected items ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_checked.png) (See [Multi Selection](Gallery-View#Multiselection) below)

The **[Base-Search-Fiter](https://github.com/k3b/APhotoManager/wiki/Filter-View)**
is used to find a set of photos by search criteria and can be saved to and loaded from a [Virtual Album/Bookmark](Bookmarks) file.

Note: If opened from a parent activity via the menu "Show in new Gallery" the 
[Base-Search-Fiter](https://github.com/k3b/APhotoManager/wiki/Filter-View) of the [Gallery-View](Gallery-View) is is prepopulated with values from the parent´s context.

The **Searchbar** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_filter.png), 
current **Folder** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png), 
current **Geo Area** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_map.png) or 
current **Date range** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_date.png) or 
current **Tags** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png)
is used to navigate in the Base-Search-Fiter`s resultset.

The **Sorter** determines the order in which the 
result photos are presented in the [Gallery-View](Gallery-View) and 
in the [Image-View](Image-View).

### <a name='Navigation'>Navigation</a>

The [Gallery-View](Gallery-View) has these elements:

* via the menu item "Filter" you can open the [Filter-View](Filter-View) to define the Base-Search-Fiter. 
* pressing the ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_filter.png) symbol opens the searchbar. 
* via the current **Folder** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) (or menu item "Folder Filter") you can open a [Folder-Picker](Folder-Picker) to pick the current Folder.
* via the current **Geo Area** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_map.png) (or menu item "Map Area Filter") you can open a [Geographic-Map](example-geosearch) to pick the current Geo Area.
* via the current **Date range** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_date.png) (or menu item "Date Filter") you can open a [Date-Picker](Folder-Picker) to pick the current Date range.
* via the current **Tags** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png) (or menu item "Select Tags") you can open a [Tag picker]() to pick included/excluded tags.
* via the menu item "Sort xxx" you see the current sort order. 
    * Example "Sort: Name ^" means "sort by name ascending". "^" means ascending; "v" means descending.
    * If you click on the "Sort xxx" menuitem you get a submenu with the different sort criteria.
    * If you select the same sort criteria again you toggle between ascending and descending.
        * Example: if current sort is "Sort: Name ^" and you select "Name" again the sort will become "Sort: Name v".
	* Note: **Sort by Date** is the date when the photo was taken. This date should never change. 
	* Note: **Sort by Last Modified**: This Date changes every time you modify the image (i.e. if you modify exif).
* the Menu **[Load Virtual Album/Bookmark from](Bookmarks)** opens a file chooser to load a previously saved filter or bookmark file.
* the Menu **Settings** opens the [Settings View](settings).
* the Menu **More ...** show more menu options because some menuoptions do not fit into current menu.
	* "Selection: Add all visible": add items to [selection](Gallery-View#Multiselection)
	* the Menu **Media Scanner** is used to scan the filesystem for new or modified photo meta data.
	* the Menu **Details** show infos about the current gallery selection.
	* the Menu **[App protected/pinned)](https://github.com/k3b/APhotoManager/wiki/AppPinning)** will disable potentially harmfull operations (copy/move/delete/edit/change Basefilter/...)* the Menu **About** opens the [](https://github.com/k3b/APhotoManager/wiki/) where you can
		
###Example Usecase

* The device contains 15000 photos.
* You [search](Filter-View) is "photos taken in 2007" (that photo date is between _2007-01-01_ and _2008-01-01_").
* If you open the [Current folder picker](Folder-Picker) you will see only those folders that contain images taken in 2007.
    * The resultset contains 79 folders with 1166 photos.
* If you open the [Current geo area picker](Geographic-Map) the map will show markers of photos taken in 2007.
    * The resultset contains 584 photos that contain geo-data.
* If you [pick the current Folder](Folder-Picker) "Job" the gallery will show only photos from folder "Job" or subfolders of "Job" from 2007.
    * Photos from other years are not visible - they are filtered out.

## <a name='Multiselection'>Multiselection Mode</a>

* If you long-tap on a photo the app enters **[multi selection mode](Gallery-View#Multiselection):** with different menu items and symbols in the actionbar:
	* ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_cancel.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_unchecked.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_checked.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_share.png) ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_delete.png)
* Taping on any photo toggles selection of that photo. A Selected photo contains a [X] symbol.
* Long-tap on a photo it will open it in the [Image-View](Image-View).
* If you open the [Geographic-Map](Geographic-Map) in [multi selection mode](Gallery-View#Multiselection) selected photos will be shown as blue markers.
* Additional symbols in the Actionbar (or overflow menu):
    * taping on the cancel symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_cancel.png) exits the [multi selection mode](Gallery-View#Multiselection).
    * taping on the **selected only** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_unchecked.png) will show only the seleceted photos. The symbol changes to ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_checked.png) 
	* taping on the **selected only** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_checked.png) again will show all photots. The symbol changes to ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_unchecked.png).
    * taping on the **Selection: add all visible** will select all [Current Visible Photos](Gallery-View#CurrentSet).
    * taping on the **Selection: remove all visible** will unselect all [Current Visible Photos](Gallery-View#CurrentSet).
	* taping on the **delete** symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_delete.png) or the "Delete" menu will delete the selected photo(s).
	* the **move/copy** menu will move/copy the selected photo(s) to a different folder.
		* Move is blocked while Media Scanner is active to avoid conflicts/inconsistent data.
	    * Pressing the "..." button or long pressing a folder in the [foder picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) allows you to create a new folder.
    * the **Show in map** menu show the selected images in the [Geographic-Map](geographic-map) with blue markers
        * Note: Green Markers are hidden in this mode.
	* the **set geo** menu allows you to change the photos geo location (latitude/longitude).
	    * The previous geo-picks for "Set Geo" are shown as blue markers if you select the geo from a map.
	    * Note: You can change size and filename of the previous-geo-picks-history through **Set Geo History XXX** in the [Settings View](settings).
    * you can send/share the selected photos via the share symbol ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_share.png).
        * if you have installed [k3b's ToGoZip](https://f-droid.org/wiki/page/de.k3b.android.toGoZip) ![](https://raw.githubusercontent.com/k3b/ToGoZip/master/app/src/main/res/drawable-mdpi/ic_launcher.png): Add the photo to a zip file
        * other options are: send photo(s) via bluetooth or mail
	* the **Start Media Scanner** asks for folder where the the "Media-Scanner" should (re-)scan *.jpg and *.jpeg files
		* if there is a ".nomedia" file in the scan-start-directory this file is removed so that the android media scanner can find this directory.
		* The internal scanner is blocked while android system Media Scanner is active to avoid conflicts/inconsistent data.

Note: If you have checked **Clear Multi-Selection** in the [Settings View](settings) the [multi selection mode](Gallery-View#Multiselection) is cancled after a command from Actionbar or Menu.
		
![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Gallery-MultiSelection.png)

## <a name='api'>Intent-API</a>

* action=VIEW/SEND/SENDTO
	* mime="* / *"
	* data=file:/path/to/['*.album'](intentapi#EXTRA_SQL) to load gallery from sql that defines a * [virtual album file '*.album'](Bookmarks).
* action=VIEW/SEND/SENDTO
	* mime="image/ *"
	* data=file:{xxx} or extra [android.intent.extra.STREAM]=file:{xxx}
	  * opens [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) with pathfilter={xxx} if {xxx} is not an image file
	  * examle file:*kreta*
		* opens [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) showing all files that contain "kreta" in its full path
	* optional extra [android.intent.extra.TITLE string](intentapi#EXTRA_TITLE) to define the title 
	* optional extra [de.k3b.extra.FILTER](intentapi#filter) to define which data is visible
	* optional extra [de.k3b.extra.SQL string string](intentapi#EXTRA_SQL) to define which data is visible
	* optional extra [de.k3b.extra.SELECTED_ITEMS string](intentapi#SelectedItems) to define the [selected items](Gallery-View#Multiselection)
* action=PICK/GET_CONTENT
	* mime="image/ *"
		* opens [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) as a **photo picker** for other apps.
	    * returns null (cancel) or intent with content-uri for the selected photo in the callers onActivityResult()
* action=PICK
	* data=geo: .... 
		* opens [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) as a " **pick geo** from photo".
	    * returns null (cancel) or intent with geo-uri for the selected posion in the callers onActivityResult()
See also

* [Walk Through: Gallery, Filter, Map, Folder picker](example-geosearch)	
* [Issues related to gallery](https://github.com/k3b/APhotoManager/labels/mod%20gallery)	
