The [Settings View](settings) is used to configure the behaviour of "A Photo Manager".

You can reach the [Settings View](settings) via the **settings** menu of 

* [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View)
* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map)
* [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View)

"A Photo Manager" has these settings

##settings

* **Language**: Allows to set gui language. Default is (device language).
* **Translate**: Starts the [Stringlate app](https://github.com/LonamiWebs/Stringlate/) to translate "A Photo Manager" to other languages. Option to automatically install Stringlate from [F-Droid app store](https://f-droid.org) if not found.
* **Clear Multi-Selection**: If checked [multi selection mode](Gallery-View#Multiselection) in [Gallery-View](Gallery-View) is canceled after a command from Actionbar or Menu
* **Use Mapsforge offline map**: if checked use [mapsforge offline map data](https://github.com/k3b/APhotoManager/wiki/geographic-map#mapsforge) else use cached online data.
* **Mapsforge offline Folder**: Where [mapsforge offline map data](https://github.com/k3b/APhotoManager/wiki/geographic-map#mapsforge) is loaded from. 
* **Max. Sel-Markers in Map**: The maximum number of **Blue selection markers** in the [Geographic-Map](geographic-map).
	* Note: This value is limited for performance/memory reason.
* History Settings for the **Set geo** command available in [Gallery-View](Gallery-View) and [Image-View](Image-View)
    * The History shows last picked geo-s as additional **blue selection markers** in the picker
    * **Set Geo History Max**: The maximum number of items of the geo-pick history
    * **Set Geo History File**: The file where the geo-pick history ist stored.
* **Slide Show Interval in millisecs**: defines the [Image-View's](Image-View) timing of menu command **slideshow**
* **Auto Hide Actionbar after millisecs**: After this time the actionbar of the [Image-View](Image-View) is automaticaly hidden. "0" means do not hide.
* **Use local *.map Map Files**: If checked use the downloaded mapsforge [offline mapfiles](http://download.mapsforge.org/). If not checked use (cached) openstreetmap online tiles.
* **Map Files Folder** defines the filesystem's directory where downloaded mapsforge [offline mapfiles](http://download.mapsforge.org/) are loaded from.
* **Big photo width/height** optimisation for [Image-View](Image-View) (since 0.5.1)
	* loding [#10 high resolution photos](https://github.com/k3b/APhotoManager/issues/10) into [Image-View](Image-View) may need up to 1,5 seconds thus preventing fast swiping through the images.
	* APhotoManager can load precalculated downscaled mini-versions (a. k. a. thumbnails) which is much faster (< 0.1 seconds) so swiping is possible again.
	* If the photo is bigger than **Big-photo-width-height-value** then it uses thumbnails to allow fast swiping.
	* Thumbnails means memoryefficient, fast, but lower-quality.
	* As soon as you zoom the full resolution image is loaded.
* **Thumbnail folder** defines the filesystem's directory where precalculated-mini-images (thumbnails) are stored and loaded from.
* **Report Folder** defines the filesystem's directory where [Bookmark files](Bookmarks) are stored and loaded from.

##Diagnostics

The Diagnostics group defines settings to support finding errors.

A Photo Manager uses the android's [logcat system](http://developer.android.com/tools/help/logcat.html) to store debug output.
When "A Photo Manager" crashes the content of the logcat is saved to a file for later analysis.

There are these diagnostics settings:

* **Error Log Folder**: Defines the filesystem's directory where logcat infos or crash reports are written to.
* **LogCat SQL**: If enabled: Write Database activity to logcat.
* **LogCat Grid/Listview**: If enabled: Writes infos about "Grid View Items" of Gallery and other lists to logcat.
* **LogCat Memory Consumption**: If enabled: Writes infos about Memory Consumption to logcat.
* **LogCat libs**: If enabled: Writes infos about of 3rd paty libs to logcat.
* **LogCat Misc.**: If enabled: Writes infos about other components to logcat.
* **Clear LogCat** clears the current logcat of the app.
* **Save LogCat to file** writes the current logcat to a file.

See also

* [Issues related to settings](https://github.com/k3b/APhotoManager/labels/mod%20settings)	