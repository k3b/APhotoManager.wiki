# **Virtual Albums** (former known as [Filter-Bookmarks](https://github.com/k3b/APhotoManager/wiki/Bookmarks))

The android app ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki) can supports virtual albums 
that are independant of locaton in the physical-filesystem.

## Background

A photo (jpg-file) is stored in exactly one physical-filesystem-folder (a.k.a. **Album**).

With other gallery apps you have to decide for each photo in which folder/album you want to store/see it.

Example: Should the photo that shows your family on holiday at a harbour go to album "2006-holiday-crete" or album "my-family" or album "harbour"?

With "A Photo Manager" you can define additional **virtual albums** that group photos independently of physical-filesystem-folders.

Technically a virtual album is a [".query" text file](intentapi#sql) that contains the conditions of the [Filter-View](Filter-View).

Examples: 

* the virtual album "my-home" contains the photos that have geo coordinates near the place where I live.
* the virtual album "my-family" contains the photos that are tagged with "family" and that are not tagged with "private".
* the virtual album "2006-holiday-crete-bestof" contains the photos that have folder-path ..../Holidays/2006-Crete/ and image-rating(quality) is 4 or more stars.
* the virtual album "me-as-a-child" contains the photos that are tagged with my name and date between X and Y.

Physical and virtual albums are typically grouped around Activities, People, Places, Themes, Projects.

In the [Folder-Picker](https://github.com/k3b/APhotoManager/wiki/Folder-Picker) Virtual Albums are displayed surrounded with **{..}**

----

**Note:** the following information is for "A Photo Manager" Version up to "0.6.4". Once #115 ("Virtual Albums in Directory Tree) is implemented this will probably change.

Virtual Albums / [Filter-Bookmarks](Bookmarks)

* are used to store parameters for a [Filter-View](Filter-View)
* are used to define the complete content of a [Gallery-View](Gallery-View)
* are stored as [.query files](intentapi#sql) in folder /storage/sdcard0/databases/sql/ 
	* Note: You can change this folder through **Report Folder** in the [Settings View](settings).
* are created in [Filter-View](Filter-View) via menu "Save bookmark as ..."
* are loaded into [Filter-View](Filter-View) via menu "Load bookmark from ..."
* are loaded into [Gallery-View](https://github.com/k3b/APhotoManager/wiki/Gallery-View) via menu "Load bookmark from ..."

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/Filter.png)

With #115 "Virtual Albums" can be stored in any folder and are displayed in the folder picker with a special symbol.
