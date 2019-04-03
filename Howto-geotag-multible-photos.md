# How To geotag multiple photo files on an android phone after you have taken them?

The android app ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki) has powerfull support for geotagged photos: [Show and find through a map](https://github.com/k3b/APhotoManager/wiki/Geographic-Map).

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/SelectArea.png)

This page describes how you can use your android device to geotag local photos (i.e. add/modify latitude/longitude to photo(s)).

* Start APhotoManager in gallery view
* use the ["filter" menu/icon](Filter-View) to find photos you want to tag:
    * filter by folder and/or date range
      * if you check "[ ] With no geo info" you get all photos that have no geo info yet.
    * ==> the gallery is populated with all photos that match the filter
* via [Gallery in multi selection mode](Gallery-View#Multiselection) mark all photos that should receive the same geo location.
    * long tap on the first image ==> it is marked with "[V]"
    * short tap on additional images from the same location
    * ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Gallery-MultiSelection.png)
* use the "set geo" menu to start tagging
    * select "pick from map" if you want to pick the geo-location from a map
      * ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/SelectArea.png)
    * select "pick from photo" if you want to pick the geo-location from a photo that has  geo-location
	* select "GPS (Location Share)" if you want to use your current gps location. 
	  * Note: You have to install the app [Location Share version 1.3.2 (or newer)](https://f-droid.org/de/packages/ca.cmetcalfe.locationshare/) to make this work.
	* select "Pick geo from Adress" if you want to translate city/streename to geo via online-openstreetmap-query. 
	  * Note: You have to install the app [Acastus Photon version 1.15 (or newer)](https://f-droid.org/de/packages/name.gdr.acastus_photon/) to make this work.
	
See also

* [Example: how to search through a map](https://github.com/k3b/APhotoManager/wiki/example-geosearch)
* [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/Geographic-Map)
* [Edit photo properties (exif)](https://github.com/k3b/APhotoManager/wiki/Exif-Edit)
* [Find through photo properties (meta data)](https://github.com/k3b/APhotoManager/wiki/Filter-View)
* [supported meta data (exif,xmp,iptc)](https://github.com/k3b/APhotoManager/wiki/Metadata)
