# A Photo Manager ![](https://raw.githubusercontent.com/k3b/AndroFotoFinder/master/app/src/main/res/drawable-hdpi/foto_gallery.png), A Photo Map, AndroFotoFinder

## Caracteristici

**Ajutor dorit in continuare [Traducere](https://crowdin.com/project/androFotoFinder)**

* Numai varianta imbunatatita android [Aplicatie Galerie ](https://github.com/k3b/AndroFotoFinder/wiki/Gallery-View) are sustinere  pentru imagini localizate pe harta cu [f-droid](https://f-droid.org/)
* Arata fotografiile din [Harta Geografica](https://github.com/k3b/AndroFotoFinder/wiki/geographic-map) in meniul [openstreetmap](http://www.openstreetmap.org)
* Construieste directorul fisierului pentru fotografii: gaseste, sorteaza, vizualizeaza, copiaza, sterge, arata pe harta, seteaza datele pentru gps , trimite, ... .
* Gaseste rapid fotografiile localizate in (sub-)fisierul de date, si/sau pe harta geografica .
* [Tradu in](https://crowdin.com/project/androFotoFinder): Engleza, (varianta 0.4.3 :) Germana, (varianta 0.4.4 :) Japoneza, Franceza

* Poti manui mari colectii de imagini (15000+ images in 1000+ folders)
* Utilizeaza furnizorul de continut imagini Android. Nu trebuie sa scanezi initial imaginea .
* Cu [Filtru-Vizualizare](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) poti gasi imagini in 
    * fisier (ierarhic) [Fisier-Urmaritor](https://github.com/k3b/AndroFotoFinder/wiki/Folder-Picker)). 
		* Non-relevant folders are hidden from folder picker (i.e. they have no images inside) .
    * wildcards that match folder/filename
    * date
    * area in [geographic map](https://github.com/k3b/AndroFotoFinder/wiki/geographic-map) (if image has GPS Exif info)
	* Searchcriteria can be saved to and later be retrieved from [Bookmarks](Bookmarks) (since 0.4.2).
* Show results in a scrollable [gallery view](https://github.com/k3b/AndroFotoFinder/wiki/Gallery-View) with 
	* support for multiple photo selection
	* file operations copy, move, delete, share, show in map, set geo
* [Image view](https://github.com/k3b/AndroFotoFinder/wiki/Image-View) features
    * image zoom
    * swiping for next/previous image
    * show extended image info (Exif, IPTC, XMP, ICC)
	* file operations copy, move, delete, rename, share, show in map, set geo
	* can be opened from any filemanager or android-s gallery 
* The [geographic map](https://github.com/k3b/AndroFotoFinder/wiki/geographic-map) 
    * shows markers at places where photos were taken.
	* can be opened as a map-viewer from any app that support "geo:"-uri-s 
	* can be opened as a "geo:" picker to select a location from a map or photo 
* File operations 
	* will also update Android's image content-provider-database
	* update xmp-sidecar-files
	* preserve file date if local android supports it.

### Screenshots

![](https://raw.githubusercontent.com/k3b/AndroFotoFinder/master/wiki/png/Gallery.png)

![](https://raw.githubusercontent.com/k3b/AndroFotoFinder/master/wiki/png/Gallery-MultiSelection.png)

![](https://raw.githubusercontent.com/k3b/AndroFotoFinder/master/wiki/png/SelectArea.png)

![](https://raw.githubusercontent.com/k3b/AndroFotoFinder/master/wiki/png/FolderPicker.png)

![](https://raw.githubusercontent.com/k3b/AndroFotoFinder/master/wiki/png/Filter.png) 
 