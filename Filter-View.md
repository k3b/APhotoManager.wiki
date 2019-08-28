The [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View) of the android app ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki)  is used to find a set of photos by search criteria. 

You can reach the [Filter-View](Filter-View) via

* tapping the filter symbol or filter menu in the [Gallery-View](Gallery-View)
* tapping the filter symbol or filter menu in the [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map)
* from any filemanager when opening a [virtual album file '*.album'](Bookmarks).

Note: While [Extended App Pinning)](https://github.com/k3b/APhotoManager/wiki/AppPinning) is active potentially harmfull operations (i.e. this filter view) are not available  

## You can search by zero, one ore more criteria:

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Filter.png)

* <a name='Find-Field'>**Find** searchtext:</a> any photo that contains searchtext in path, filename, title, description or tag will be shown.
	* You can enter sub-expressons seperated by a blank " " (new in verson 0.7.0, #113)
		* Example if you enter Find="crete friday" you may find a photo that has tag="crete" and description="We arrived friday evening" (which contains "friday). "crete" and "friday" are sub-expressions seperated by " ".
* **Path** name: a combination of folders and photo file name
	* you can [pick a folder](Folder-Picker) with the "..." button.
	* you can enter a search pattern using the **%** as wildcard.
	* Example: searching for path "%kreta%" include these files
		* /mnt/extsd/media/photos/Urlaub/0709Kreta/Ausfluee/AgiosNicolaus/07Kr043.jpg
		* /mnt/extsd/media/photos/Maps/Kreta.jpg
* **Date** when the photo was taken. The first field is **from-date** the second field is **to-date** 
	* you can pick a date range through the **Date picker** with the "..." button. 
	* you can enter a start-date and/or a end-date in the format yyyy-mm-dd .
	* Example: 
		* searching for date "2007-01-01" and "" will show photos taken since 2007.
		* searching for date "" and "2008-01-01" will show photos taken before jan 1st 2008.
		* searching for date "2007-01-01" and "2008-01-01" will show photos taken in 2007.
* **[ ] public images** and/or **[ ] private Images** 
	* Public images are visible in any Gallery-app/Photo-Picker that use the android-system-media-database.
	* Private images are only visible in "A Photo Manager" if the in private images are enabled in the [filter](Filter-View).
		* technically private images are filename.jpg files renamed to filename.jpg-p that get an additional TAG "PRIVATE".
	* In the [edit photo properties (exif)](Exif-Edit) you can make a public image private (and vice versa) by selecting Public or Private (new in version 0.6.3).
	* "Public" or "Private" can be stored in [Virtual Album/Bookmark-filter-files](Bookmarks) and [".apm"-AutoProcessingRule-Files](AutoProcessing)
	* See also [#100](https://github.com/k3b/APhotoManager/issues/100)
* [Tags](Tags)
	* **[ ] With no Tags**: if checked Images with no Tags are shown
	* **+Tags** Images that contain all these Tags are shown (logical AND)
	* **-Tags** Images that contain one of these Tags are **not** shown (logical AND-NOT)
	* you can [pick tags](Tags#Filter) with the "..." button.
		* tags marked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png) correspond to **+Tags**
		* tags marked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png) correspond to **-Tags**
	* Example: if you mark the tags *peter*, *harbour", *night* with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png) and the tag "winter" with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png) then you will get all pictures of *peter* at a *harbour" at *night* that are not related to "winter". 
* Rating: 5=best .. 1=worst or 0/null unknown
	* Example: if you select 2 stars then only images with 2 or more stars are shown
* geo
	* [ ] With no geo info: When checked 
		* only photos without geo-infos are visible
		* input fields for latitude/longitude are hidden.
	* **Geo Area** where the photo was taken as Lat(itude north) and Lon(gitude east).  The first field is **from** the second field is **to** .
		* you can pick a geo area through the [Geographic-Map](example-geosearch) with the "..." button. 
		* you can enter a start and/or a end valus in decimal degrees format.
		* negative values indicate latitude south or longitude "west".
* **Last Modified** when the photo was last modified (i.e. exif data was changed)  
* ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_accept.png) or "Ok" button takes the current filter and updates the caller:
  * [Gallery-View](Gallery-View): to update which photos are visible.
* ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_cancel.png) or "Cancel" button or the back button closes the picker without affecting [Gallery-View](Gallery-View).
* ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_undo.png) or "Delete/Clear Filter" sets all filter fields to empty which means "no filter".

Each field in the [Filter-View](Filter-View) corresponds to a field of [EXTRA de.k3b.extra.FILTER](intentapi#filter) of the [Intent API](https://github.com/k3b/APhotoManager/wiki/intentapi).

Note: When you tab the **history button** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_history)
at the end of an edit field you get a popup where you can select one of the 10 previous values.			
			
Menu commands

* If you press the "Save Virtual Album/Bookmark as ..." menu you will be asked for the name of a [Virtual Album/Bookmark](Bookmarks) file where the [Current criteria](filterconcept) will be saved to.
* If you press the "Load Virtual Album/Bookmark from ..." menu  you can choose which [Virtual Album/Bookmark](Bookmarks) file should be loaded into the filter fields.
	* If you long-press on a [Virtual Album/Bookmark](Bookmarks)-file you get a contextmenu
		* Edit to load the selected [Virtual Album/Bookmark](Bookmarks)-file into a text editor
		* Rename to change the name of the selected [Virtual Album/Bookmark](Bookmarks)-file
		* Delete to delete the selected [Virtual Album/Bookmark](Bookmarks)-file
* menu command **details** : show the sql that belongs to current filter plus the number of matching photos. 

See also

* [Walk Through: Gallery, Filter, Map, Folder picker](example-geosearch)	
* Use [edit photo properties (exif)](Exif-Edit) to edit the properties (exif) of a photo.
* [photo properties (exif): tags, title, description, ... from exif,xmp,iptc](https://github.com/k3b/APhotoManager/wiki/Metadata)
* [Filterconcept: Working with Base-filter plus Sub-filter](filterconcept)
* Walkthrough Filter Drill Down: Working with [Picker Show-In-New](Howto-filter-drill-down)
* [Issues related to filtering](https://github.com/k3b/APhotoManager/labels/mod%20filtering)
