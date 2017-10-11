# Walk through / example: Find geo-tagged photos in an area through a map

From [Gallery-View](https://github.com/k3b/AndroFotoFinder/wiki/Gallery-View)
press the filter button ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_filter.png) (on small screens use Menu "Filter")
to open the [Filter-View](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) where you can enter what you are searching for.

![](01-gallery-search.png)

If you want to find photos from a geographic region press the [...] behind lat(itude) lon(gitude) 
to open the [map area filter picker](https://github.com/k3b/AndroFotoFinder/wiki/geographic-map)

![](03-map-europe.png)

The map shows green markers where photos where taken/geo-tagged. The numer indicates how many photos belong to the marker.
In the example i whant to find photos from south-west Gan Canaria, west of Africa.

![](04-map-canaries.png)

When you zoom the map you will see that the green markers (and the number of photos they present) 
are split.

![](05-map-zoom-granCanaria.png)
![](06-map-zoom-granCanaria-menu.png)

* If you tap on a green marker it becomes red ("current selected item") and one of the images belonging to the marker is displayed in the lower right corner.
* If you long-tap on a marker you get a context menu.
* If you press "Zoom to fit" the map zooms-in so that all images belonging to the marker are filling the map.

![](07-map-zoom-granCanaria-se.png)
![](08-map-zoom-granCanaria-se-menu.png)
![](09-map-zoom-granCanaria-se-puertoDeMogan.png)

Continue to zoom until the map shows the area where you want to see photos from.

If you press the [OK] button the coordinates of the current visible map area (Puerto de Mogan) are transfered to the 
[Filter-View](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View). There you can add additional filter expressions if you want.

I have added "-Tags Leute" (Leute german for people). 
"-Tags" means exclude images with certain tags/keywourds so that the gallery will not show images of people for privacy reasons.

![](10-find-geo.png)
![](11-gallery-gc-puerto.png)

After pressing the accept button ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_accept.png) you see the 
[Gallery-View](https://github.com/k3b/AndroFotoFinder/wiki/Gallery-View) which contains only photos of selected area.

## Album based versus filter based gallery

You may ask yourself: How is this different from other Gallery apps? Just navigate to the "Puerto de Mogan" album (or file-folder) to find these images.

This is true if you have a "Puerto de Mogan" album and finding this album is easy.

I have nearly 1,000 image folders with more that 18,000 photos on my android tablet. So finding the folder may not be that easy.

To See what i mean press the folder button ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) (on small screens use Menu "Folder Filter"). 

![](20-folder-picker.png)

This [Folder-Picker](https://github.com/k3b/AndroFotoFinder/wiki/Folder-Picker) only show those directories that contains photos that match current filter.

* /mnt/extsd/media/photos/Urlaub (2+7)(+200)

This text has the following meaning: 

* All images from the current filter are in the folder ...photos/Urlaub (Urlaub=german for holidays)
* (2+7) means: directly below "Urlaub" are 2 matching subfolders plus +7 subsubfolders.
* (0+200) means: directly below "Urlaub" are 0 photos and a total of +200 in all subsubfolders.

if you tap on "/mnt/extsd/media/photos/Urlaub (2+7)(+200)"

* the folder opens 
* in the lower right corner you see an image that is inside the selected folder
* you see the contained subfolders
  * 0804GranCanaria/vonXXXX/PuertoDeGogan (4)(40+22)
  * 16GranCanaria (2)(+111)

In this example I have been twice in PuertoDeGogan in 2008 and 2016. All matching photos are shown in one gallery view.

If you press the [OK] button in the folder picker you can further filter 
the photos (i.e only photos inside/below "16GranCanaria" ) . 
