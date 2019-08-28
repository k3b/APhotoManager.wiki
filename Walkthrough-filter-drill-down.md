## Walkthrough Filter Drill Down: Working with [Picker Show-In-New](Walkthrough-filter-drill-down)

**Filter Drill Down** is the process to refine search/filter until you have found the images you want.

All Pickers ([Folder-Picker](Folder-Picker), Date-Picker, [Tag picker](Tags), [Geo-Area-Picker](Geographic-Map)) have long-press context menu
that allows to open a new sub-view ([Gallery-View](Gallery-View), [Geographic-Map](Geographic-Map) or [Image-View](Image-View))
filtered by current selected picker item.

Example

### Start with an empty [base filter](Filter-View): 21259 photos

* Open the [Gallery-View](Gallery-View) 
* ==> you see "(21259) photos"

### First drill down: Tag="Peter" : 407 photos

* In menu select "Tag Filter" to open the [Tag picker](Tags)
* Long-press on tag "Peter" to open the contextmenu
* In contextmenu press "Show in ..." to open the "Show in ..." sub menu
* ==> you see
  * Show in new gallery (407)
  * Show in map (407)
  * Show Photos (407)
* Note: You may need to scroll down the contextmenu to see all menu items.
* Note: (407) means there are 407 photos tagged with label "Peter"
* Select "Show in new gallery (407)" to open a new gallery filtered by Tag "Peter"
* ==> you see "(407) photos"

### Second drill down: Folder=".../holidays/Crete": 59 photos

* press "folder symbol" ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) or (menu **"Folder Filter"**) to open the [Folder-Picker](Folder-Picker)
* Note: The folder picker only shows folders that conain photos tagged with "peter".
* In [Folder-Picker](Folder-Picker) navigate to ".../holidays/Crete"
* Long-press on folder "Crete" to open the contextmenu
* In contextmenu press "Show in ..." to open the "Show in ..." sub menu
* ==> you see
  * Show in new gallery (429)
  * Show in new gallery (59)
  * Show in map (429)
  * Show in map (59)
  * Show Photos (429)
  * Show Photos (59)
* Note: (429) means there are 429 photos inside folder "Crete"
* Note: (59) means there are 59 photos that have folder "Crete" plus basefilter (tag="Peter")
* Select "Show in new gallery (59)" to open a new gallery filtered by Tag="Peter" and folder="Crete"
* ==> you see "(59) photos"

### Third drill down: Date=2013/07/03 : 3 photos

* In menu select "Date Filter" to open the Date-Picker
* Note: The Date-Picker only shows dates that match the current filter (Tag="Peter" and folder="Crete").
* In Date-Picker navigate to "2013/07/03"
* Long-press on date "2013/07/03" to open the contextmenu
* ==> you see
  * Show in new gallery (47)
  * Show in new gallery (3)
  * Show in map (47)
  * Show in map (3)
  * Show Photos (47)
  * Show Photos (3)
* Note: (47) means there are 47 photos on date "2013/07/03"
* Note: (3) means there are 3 photos that have date "2013/07/03" plus basefilter (tag="Peter" and folder="Crete")
* Select "Show in new gallery (3)" to open a new gallery filtered by Tag="Peter" and folder="Crete" and date "2013/07/03"
* ==> you see "(3) photos"
	* Note: if you open the [filter view](Filter-View) then you can see the current base filter (Tag="Peter" and folder="Crete" and date "2013/07/03")

### Fourth: Undo the last third drill down : 59 photos

* In [Gallery-View](Gallery-View) with " **(3)** photos" press the back key.
* ==> You see the Gallery-View with " **(59)** photos" 
	* Note: if you open the [filter view](Filter-View) then you can see the current base filter is rolled back to Tag="Peter" and folder="Crete"


See also

* [Walk Through: Gallery, Filter, Map, Folder picker](example-geosearch)	
* [Filter-View](Filter-View)
* Use [edit photo properties (exif)](Exif-Edit) to edit the properties (exif) of a photo.
* [photo properties (exif): tags, title, description, ... from exif,xmp,iptc](https://github.com/k3b/APhotoManager/wiki/Metadata)
* [Folder-Picker](Folder-Picker)
* [Filterconcept: Working with Base-filter plus Sub-filter](filterconcept)
* Walkthrough Filter Drill Down: Working with [Picker Show-In-New](Walkthrough-filter-drill-down)
* [Issues related to filtering](https://github.com/k3b/APhotoManager/labels/mod%20filtering)
* Implementation of this feature in Ticket [#147](https://github.com/k3b/APhotoManager/issues/147)
