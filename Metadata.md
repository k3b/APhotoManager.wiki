This Page shows technical details of supported image meta data

In "A Photo Manager" **image meta data** is used to [find photos](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View).

## <a name='fields'>Supported fields:</a> 

* Path : Absolute path with file name to jpg file
* DateTimeTaken : When the photo was taken (in local time or utc)
* Latitude: in degrees north. (-90 .. +90)
* Longitude: in degrees east. (-180 .. + 180)
* Tags: aka Keywords/Categories/VirtualAlbum (Since 0.6.0)
* Added in 0.6.0 in scanner/mediadb but without edit/show support
  * Title: Short text used as caption 
  * Description: Longer text, may have more than one line
  * Rating: 5=best .. 1=worst or 0/null unknown

Note: A complete, up to date list can be found in [IMetaApi.java](https://github.com/k3b/APhotoManager/blob/FDroid/fotolib2/src/main/java/de/k3b/media/IMetaApi.java)

Note: In [Image-View](https://github.com/k3b/AndroFotoFinder/wiki/Image-View) menu command **details** you can see the image meta data (Exif, IPTC, XMP, ICC)

## <a name='standards'>Exif, xmp and iptc:</a> 

There are different standards to store meta data for jpg images

* [jpg exif segment](https://en.wikipedia.org/wiki/Exif)
  * Android can read and write the EXIF standard elements.
  * Since version 0.6.1 APhotoManager can read and write non-standard EXIF elements for tags, title, description
* [jpg iptc segment](https://en.wikipedia.org/wiki/International_Press_Telecommunications_Council) 
  * not nativly supported by android. 
  * APhotoManager read support since version 0.6.1
  * Currently there is no android library to write iptc-meta-data inside jpg files
* [xmp format](https://en.wikipedia.org/wiki/Extensible_Metadata_Platform) 
  * not nativly supported by android. 
  * may be embedded in jpg files
    * APhotoManager can read this since version 0.6.1
    * Currently there is no android library to write xmp-meta-data inside jpg files
  * may be stored in seperate [external sidecar files](https://en.wikipedia.org/wiki/Sidecar_file)
    * APhotoManager can read and write this since version 0.6.0
* csv format compatible with [ExifTool](https://en.wikipedia.org/wiki/ExifTool) is used for mass update of several images (importing/exporting) 
  * for details see [pc android meta sync](https://github.com/k3b/AndroFotoFinder/wiki/sync) for details.


## <a name='Mapping'>Mapping:</a> 

Since there are different standard/non-standard fields where meta data can be stored
the APhotoManager fields are mapped to EXIF, iptc and/or xmp fields. 

### Notation

* EXIF:xxxx Standard jpg-exif field that APhotoManager can read and write since 0.3.4
* EXIF?:xxxx Non Standard jpg-exif field (introduced by microsoft) that APhotoManager can read and write since 0.6.1
* XMP-file:xxxx external sidecar file in XMP format that APhotoManager can read and write since 0.6.0
* XMP-jpg:xxxx in jpg embedded XMP format that APhotoManager can read since 0.6.1
* iptc:xxxx in jpg embedded iptc format that APhotoManager can read since 0.6.1

## <a name='Details'>Mapping Details:</a> 

* Precedence: EXIF - XMP-file - EXIF? - XMP-jpg - iptc
* Rule: Fields that APhotoManager can write over fields that it can read but not write
* Rule: Standard fields over non-standard fields
* Note: The complete up to date mapping can be found in [apmJpg2xmp.args](https://github.com/k3b/APhotoManager/blob/master/fotolib2/src/test/resources/de/k3b/media/apmJpg2xmp.args)	

* Path : File System
  * MediaStore.Images.Media.DATA
* DateTimeTaken : EXIF:CreateDate < XMP-file:XMP-xmp:CreateDate < XMP-jpg:XMP-xmp:CreateDate
  * MediaStore.Images.Media.DATE_TAKEN
* Latitude: EXIF:GPSLatitude < XMP-file:XMP:GPSLatitude < XMP-jpg:XMP:GPSLatitude
  * MediaStore.Images.Media.LATITUDE
* Longitude: EXIF.GPSLongitude < XMP-file:XMP:GPSLongitude < XMP-jpg:XMP:GPSLongitude
  * MediaStore.Images.Media.LONGITUDE
* Title: XMP-file:XMP-dc:Title < EXIF?:XPTitle < XMP-jpg:XMP-dc:Title < IPTC:Headline
  * MediaStore.Images.Media.TITLE
* Description: EXIF:ImageDescription < XMP-file:XMP-dc:Description < EXIF?:XPSubject < XMP-jpg:XMP-dc:Description < iptc:Caption-Abstract  < File:Comment
  * MediaStore.Images.Media.DESCRIPTION
* Tags: XMP-file:XMP-dc:Subject < XMP-jpg:XMP-dc:Subject < IPTC:Keywords
  * MediaStore.Video.Media.TAGS
* Rating: XMP-file:XMP:Rating < EXIF:Rating < XMP-jpg:XMP:Rating
  * MediaStore.Video.Media.BOOKMARK
