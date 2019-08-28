## [Filterconcept: Search/Filtering/Current Visible Photos: Working with Base-filter plus Sub-filter](filterconcept)

Image files have [poperties (file-, exif-, xmp-, iptc- metadata)](https://github.com/k3b/APhotoManager/wiki/Metadata) that ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki)
can [Edit](Exif-Edit) and that can be used to [Search/Find/Filter Photos](filterconcept). This page describes the basics of _filtering_ .

Both [Gallery-View](Gallery-View) and [Geographic-Map](Geographic-Map) show only 
those photos of the device which are _current visible_.

Definition: **Current visiblity** = _(Base-)Filter_ + _xxx-Filter_ + _Sort-Order_ .

### <a name='Base-Filter'>(Base-)Filter</a>

The **Filter** (aka Basefilter)  can combinde multible search/filter criteria ( menu "Filter" opens the [Filter-View](https://github.com/k3b/APhotoManager/wiki/Filter-View)) .

Basefilter Example:  

* You can search photos about "peter" which are "taken in 2007". This translates to 
  * the text "peter" is contained in path, title, description, tags and
  * photo-date is between _2007-01-01_ and _2008-01-01_

### <a name='Filter'>xxx-Filter</a> (or "search by xxx")

Additionally to basefilter a Photos can be filtered (or serached or found) by one of these

* Searchbar : **Any Text** that is contained in eigther folder-path, filename, tags, title, description (the ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_filter.png) symbol opens the searchbar) **New in version 0.7.0**
* Folder-Picker: **Path** (aka "filesystem folder" or "album" or **Virtual Album**) ( "![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png)" or menu "Folder Filter")
* Geo-Picker: **Geo Area** ( ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_map.png) or menu item "Map Area Filter")
* Date-Picker: **Date range** when the photo was taken ( ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_date.png) or menu "Date Filter") **New in version 0.7.0**
* Tag-Picker: **Tags** ( ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png) or menu item "Tag Filter")

_xxx_ is either path, date, geo, tags.

Only photos that match "xxx-Filter" are shown. 

### <a name='Sort-Order'>Sort-Order</a>

The **Sorter** determines the order in which the 
result photos are presented in the [Gallery-View](Gallery-View) and 
in the [Image-View](Image-View). Pphotos can be sorted by

* Name (folder path plus filename)
* Date (with time when the photo was taken) 
* Place (geo or gps coordinate)
* Rating (5=best .. 1=worst or 0/null unknown)
* Last Modified (date and time when the jpg photo file was last modified i.e. modifying exif geo).
* Width (of the photo in pixel)
* Size (of the jpg photo file in bytes)
* Sortorder
  * ^ means assending (from smaller to bigger)
  * v decending (from bigger to bigger)

See also

* [Walk Through: Gallery, Filter, Map, Folder picker](example-geosearch)	
* [Filter-View](Filter-View)
* Use [edit photo properties (exif)](Exif-Edit) to edit the properties (exif) of a photo.
* [photo properties (exif): tags, title, description, ... from exif,xmp,iptc](https://github.com/k3b/APhotoManager/wiki/Metadata)
* [Folder-Picker](Folder-Picker)
* [Filterconcept: Working with Base-filter plus Sub-filter](filterconcept)
* Howto Filter Drill Down: Working with [Picker Show-In-New](Howto-filter-drill-down)
