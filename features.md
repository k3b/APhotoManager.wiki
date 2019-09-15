# ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/app/src/main/res/drawable-hdpi/foto_gallery.png) "A Photo Manager" with "A Photo Map", AndroFotoFinder

Enhanced Android [Gallery App](https://github.com/k3b/APhotoManager/wiki/Gallery-View) to manage local photos: [geo map](https://github.com/k3b/APhotoManager/wiki/example-geosearch), 
find, sort, view, copy, delete, set gps exif data, send, ... .

## Features

* Can handle big image collections (20000+ images in 1000+ folders).
* Uses Android's image content-provider. No initial image scan neccessary.
* Extended photo media scanner for Exif, IPTC, XMP
* Free, opensource, no adds, no user tracking, available on [f-droid](https://f-droid.org/) but not on google-play
* [Translations](https://crowdin.com/project/AndroFotoFinder): &nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/ar-home">ar</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/de-home">de</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/home"   >en</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/it-home">it</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/fr-home">fr</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/ja-home">ja</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/nl-Home">nl</a>,&nbsp;pl,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/pt-home">pt</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/ro-home">ro</a>,&nbsp;ru&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/tr-home">tr</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/uk-home">uk</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/zh-CN-home">zh-CN</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/zh-TW-home">zh-TW</a>
	* [![Crowdin](https://d322cqt584bo4o.cloudfront.net/androFotoFinder/localized.svg)](https://crowdin.com/project/androFotoFinder)<a href="https://github.com/k3b/APhotoManager/issues/21">Help us to translate into other languages.</a>
		
---

* The [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View) can find images via
    * folder (with hierarchical [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker)). 
		* Non-relevant folders are hidden from folder picker (i.e. they have no images inside) .
    * wildcards that match folder/filename
    * area in [geographic map](https://github.com/k3b/APhotoManager/wiki/example-geosearch) (if image has GPS Exif info)
	* [tags(keywords)](https://github.com/k3b/APhotoManager/wiki/Tags), 
	* date, title, description, rating
	* Searchcriteria can be saved to and later be retrieved from [Virtual Albums/Bookmarks](https://github.com/k3b/APhotoManager/wiki/Bookmarks).
* Show results in a scrollable [gallery view](https://github.com/k3b/APhotoManager/wiki/Gallery-View) with 
	* support for multiple photo selection
	* file operations copy, move, delete, share, show in map, set geo, set [tags(keywords)](https://github.com/k3b/APhotoManager/wiki/Tags), [edit photo properties (exif)](Exif-Edit)
* [Image view](https://github.com/k3b/APhotoManager/wiki/Image-View) features
    * image zoom
    * swiping for next/previous image
    * show extended image info (Exif, IPTC, XMP, ICC)
	* file operations copy, move, delete, rename, share, show in map, set geo, set tags (keywords), [edit photo properties (exif)](Exif-Edit)
	* can be opened from any filemanager or android-s gallery 
* [edit photo properties (exif)](Exif-Edit) of photo(s): date, title, description, [tags(keywords)](https://github.com/k3b/APhotoManager/wiki/Tags), geo, rating, ....
* The [geographic map](https://github.com/k3b/APhotoManager/wiki/geographic-map) 
    * shows markers at places where photos were taken.
	* can be opened as a map-viewer from any app that support "geo:"-uri-s 
	* can be opened as a "geo:" picker to select a location from a map or photo
	* can open and show *.gpx and *.kml files.
* File operations 
	* will also update Android's image content-provider-database
	* update xmp-sidecar-files (either file.xmp or file.jpg.xmp) (See also [Settings Meta Write changes](settings#metawrite) and [Settings xmp sidecar file](settings#xmptype))
	* preserve file date if local android supports it.

### See also:

* [Walk Through: Gallery, Filter, Map, Folder picker](example-geosearch)	
	
### Screenshots

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Gallery.png)

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Gallery-MultiSelection.png)

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/SelectArea.png)

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/FolderPicker.png)

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Filter.png) 
