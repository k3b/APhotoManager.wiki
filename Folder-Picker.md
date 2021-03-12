# ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) [Folder-Picker](Folder-Picker)

The [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) of the android app ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki) is used to select or pick a album/folder/file-directory.

You can reach the [Folder-Picker](Folder-Picker) via

* the "folder symbol" ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_folder.png) or menu **"Folder Filter"** in the [Gallery-View](Gallery-View)
* the menu **"Copy"** or **"Move"** in the [Gallery-View](Gallery-View) in multiselection mode
* the "folder picker" and the "date picker" in the [Filter-View](Filter-View)

In the top area is the **"path bar"** : a list of button where each button represent a folder in the current path.

Below you find a **list** of folders and sub-folders.

In the button area you have buttons **OK**, **Cancel** and a **preview image**

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/FolderPicker.png)

## Features:

* Foldernames surrounded by "[...]" or "* [...]" are **hidden folders** (i.e. contain a ".nomedia" file or folder name starts with ".").
  * you can move or copy images here but images in hidden folders will not be visible in the gallery.
  * when you "scan media" on a "* [...]" folder this folder will be unhidden. (i.e. the ".nomedia" is deleted)
* Foldernames that start with **"&sect;"** contain a [".apm"-AutoProcessingRule-File](AutoProcessing)
  * If you move or copy one or more images into this folder then filename will be changed and photo properties (exif) (tags, gps, title, ....) will be added if neccessary.
* Foldernames that are sorounded with **{..}** are [**Virtual Albums**](https://github.com/k3b/APhotoManager/wiki/Bookmarks).
* Note: The numers behind the folder-names indicate how many sub-folders/photos belong to the folder. Example _"AgiosNicolaus (2):(33+15)"_ has the following meaning:
  * "(2)" The folder "AgiosNicolaus" has 2 subfolders with images
  * ":(33+15)" The folder "AgiosNicolaus" contains 33 photos and subfolders of it contain +15 photos.
* If you tap on a (sub)folder in the **list** or a button in the **path bar** 
  * the **current folder path** is updated
  * the folder picker navigates to that path 
  * and a photo belonging to the folder is displayed in the lower right corner.
* If you long tap on a (sub)folder in the **list** or a button in the **path bar** you get a context menu for the folder
  * Note: You may need to scroll down the contextmenu to see all menu items.
  * **Copy** copy current folderpath to clipboard
    * You can **Paste** the path when you _Create a new Folder_ or when you [Edit a ".apm"-AutoProcessingRule-File](AutoProcessing).
  * **Create Folder** to create a folder when copying/moving files.
  * **Rename** Folder   
  * [**Edit Photo Autoprocessing**](AutoProcessing) to create or modify the ".apm"-AutoProcessingRule-File for this folder.
  * **"Show in ..."** (improved in 0.7.5) displays a submenu
	  * **"Show in new Gallery"** opens a new [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) filtered by selected folder.
		* The number behind the text indicate how many photos will be visible in the new gallery.
		* If you have an active [base-filter](Filter-View) then you may see the menu-item twice with different photo counts: "show" can be invoked either with filter selected-directory-only or with [base-filter](Filter-View)+selected-directory. See ["Filter Drill Down: Working with Picker Show-In-New"](Howto-filter-drill-down)" for details.
	  * **"Show in map"** opens a new [Geographic-Map](geographic-map) filtered by selected folder
	  * **"Show Photo(s)"** opens the [Image-View](Image-View) to show only those photos belonging to selected folder.
  * **[Open in Filemanager](https://github.com/k3b/APhotoManager/issues/99)**: open this directory in a filemanager app.
	  * only available if at least one filemanager is installed that supports ACTION_VIEW with mime either "resource/folder" or "vnd.android.document/directory".
	  * (i.e. Simple filemanager)
  * **Details**: show infos about the selected folders: Number of photo-files/ Megabytes.
  * **Repair duplicates** : The gallery may show identical images at different folders. This command will try to fix this type of problem. (only visible when the folder is a sym-link-folder which should not be in the media db)
    * Example: the media db may contain /storage/sdcard0/hello.jpg and /mnt/sd/hello.jpg which are physically the same jpg.
  * **Hide Images**: Make all images and video below this folder invisible: Remove files from media-db and add ".nomedia" file that prevents the media scanner from re-adding them.
    * the hidden folder will be displayed as "*[...]"
	* Hide is blocked while Media Scanner is active to avoid conflicts/inconsistent data.
	* you can undo "hiding images" if you select a hidden folder "*[...]" and select **Mediadatabase.../Mediafile Scanner**.
* The "Ok" button takes the current folder-path and updates the caller:
  * [Gallery-View](Gallery-View): to update which photos are visible.
  * [Filter-View](Filter-View): set the path value.
  * When called from _move/copy photo to_ executes the move/copy command.
* The "Cancel" button or the back button closes the picker without affecting [Gallery-View](Gallery-View), [Filter-View](Filter-View) or aborting current move/copy command.
* You can swipe the **path bar** to left/right to scroll to path-buttons on the right or left.

Note: 

If you have photos from more that 20 different years you can configure the date picker in [Filter-View](Filter-View) 
to shows an additional hirarchy level "decade" which means "10-years". Example the decade "2010*" means between 2010..2019. 
For details see [Settings View](settings) under **Date Picker as decades**.

See also

* [Walk Through: Gallery, Filter, Map, Folder picker](example-geosearch)	
* [Filter-View](Filter-View)
* Use [edit photo properties (exif)](Exif-Edit) to edit the properties (exif) of a photo.
* [photo properties (exif): tags, title, description, ... from exif,xmp,iptc](https://github.com/k3b/APhotoManager/wiki/Metadata)
* [Folder-Picker](Folder-Picker)
* [Filterconcept: Working with Base-filter plus Sub-filter](filterconcept)
* Howto Filter Drill Down: Working with [Picker Show-In-New](Howto-filter-drill-down)
