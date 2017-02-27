Tags are a powerful tool to find and group photos. 

Example: Show all photos 
of *peter* at a *harbour" at *night*. 

*peter*, *harbour", *night* (and other words you choose) are tags that 
can be attached to photos.

Keywords, Categories, Searchterms, Descriptionelements or Virtual-Albums are synonyms for Tags.

The Tag Dialog is used in these Scenarios:

* [Usage](Tags#Usage): How to use/find/mark/add/delete Tagnames
* [Find/Filter](Tags#Filter): Example: I want to see photos of *peter* at a *harbour" at *night*
* [Edit Photo](Tags#Photo): Example: In Selected Photos add tags *peter*, *harbour", *night* and remove tag "winter"

## <a name='Usage'>Usage: How to use/find/mark/add/delete Tagnames</a>

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/tags.png)

* The main part of the dialog is the List of Tags.
* The tags are organized and displayed similar to file-paths: 
	* Example: tag "Holiday" contains the subtags "Beach", "Excursion" and "Habour".
	* Example: the tag "Habour" is displayed as ".../Holiday/Habour" because it is below parent tag "Holiday".
* If you long-tap on a tagname you get a **context-menu:**
	* **Create new Tag** to add new childtag below the tapped parent tag.
		* Note you can add more than one child tag if you seperate them with ","
			* Example: if you long tap on "Holiday" and enter "Beach,Excursion,Habour" you will add three subtags below "Holiday".
		* Note you can add a tag path by using path seperator "/"
			* Example: if you long tap on "People" and enter "Family/Peter" you will add "Family" to "People" and "Peter" to "Family.
			* Example: if you long tap on "Holiday" and enter "/People/Family/Peter" you will create root category "People", add "Family" to "People" and "Peter" to "Family. Note the preceeding "/" before "People"
	* **Rename** rename the Text of the selected Tag. 
		* optionally you can choose if you want tho change the tags in the affected photos, too.
		* Note you can modify the tag hirarchy via rename:
			* Example: Rename "Peter" to "Family/Peter" will insert a new hirarchy element.
			* Example: Rename "Peter" to "/People/Peter" will move "Peter" directly below "People".
	* **Delete** delete the selected tag.
		* optionally you can choose if you want to delte the child-tags, too.
		* optionally you can choose if you want tho remove the tag from the affected photos, too.
	* **Cut** cut selected tag with sub-tags to clipboard
	* **Copy** copy selected tag with sub-tags to clipboard
	* **(Paste)** After cut or copy you can paste the tags with sub-tags below selected Tag.
* In front of the tag-path are marker buttons
	* If you tap on a marker button you toggle the marker between on and off


The List shows tags that

* match the **incremental search** edit field or
* that is bookmarked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_bookmark.png) or
* that is marked with add ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png) or remove ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png) or
* that is already included in at least one of the selected photos

* In **incremental search mode** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_IncrementalSearch.png) there is **incremental search** edit field: tags that match are shown
* In **bookmark mode** ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_TagBookmarkMode.png) the incremental search and it-s result are hidden.
* You can toggle between ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_IncrementalSearch.png) and ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_TagBookmarkMode.png) by tapping them.

Example:

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/tags.png)

The tags 


## <a name='Filter'>Find/Filter Tags</a>

In "A Photo Manager" you can find photos via tags through 

* the tags-[...] button in the [Filter-View](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View)
* the **Select Tags** menu or ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png) symbol in [Gallery-View](Gallery-View) in non multiselection mode.

In Filtermode the checkmarks in the tag list have this meaning

* Images must contain **all** tags that are marked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png).
* Images must **not** contain any tags marked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png)
	* Example: if you mark the tags *peter*, *harbour", *night* with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png) and the tag "winter" with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png) then you will get all pictures of *peter* at a *harbour" at *night* that are not related to "winter". 
* Tags bookmarked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_bookmark.png) will not be removed by the search filter


## <a name='Photo'>Image: Add and Remove Tags</a>

In "A Photo Manager" you can add/remove tags of one or more (selected) photos through 

* the **Set Tags** menu or ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png) symbol in [Gallery-View](Gallery-View) in multiselection mode.
* the **Set Tags** menu or ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png) symbol in [Image-View](https://github.com/k3b/AndroFotoFinder/wiki/Image-View).

In photo-tagging mode the checkmarks in the tag list have this meaning

* Tags that are marked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png) will be added to the selected images.
* Tags that are marked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png) will be removed from the selected images.
* Tags bookmarked with ![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_bookmark.png) will not be removed by the search filter


The Tag-Dialog 

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/tags.png)

The following description assumes that you have selected one or 
The list shows all tags that are currently in use by one of 

If you enter a The edit field in the top row is used to 

* a header filter section where you search for existing tagnames
* a list of tags

todo images in tag-branch must move to master

 
 
s_bookmark.png 

s_accept
s_cancel

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png)
![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_add.png)
![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_remove.png)
![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_bookmark.png)
![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/s_tag.png)


icon-longpress : select tag-hirarchy for that icon

delete
	Tag: which sould be deleted from list of all tags
	Delete children: if checked tags that are below the current tag will also be deleted from list of all tags.
	Remove tags from photos: when delting tag(s) from list of all tags also remove the tag assignment from photos
		(17) means the tag(s) are referenced from 17 photos.
		