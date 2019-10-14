You can use ["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki) as a [android gallery app](https://github.com/k3b/APhotoManager/wiki/Gallery-View) 
that supports editing and finding photos via properties (aka metadata, exif, xmp, iptc).

This Page shows technical details of supported photo properties (meta data)

See also:

* [edit photo properties (exif)](https://github.com/k3b/APhotoManager/wiki/Exif-Edit)
* [find photos](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) 
* [define Virtual ALbums](https://github.com/k3b/APhotoManager/wiki/Bookmarks)
* [Export properties as csv in a Backup/Zip](Backup-to-zip#csv)
* [autoprocessing](https://github.com/k3b/AndroFotoFinder/wiki/AutoProcessing)
* [supported photo properties (exif,xmp,iptc)](Metadata)
* [pc android photo properties sync](https://github.com/k3b/APhotoManager/wiki/sync)
* [Example: Take photos on android, autoprocessing (rename and add exif while move), transfer to pc](https://github.com/k3b/APhotoManager/wiki/cameraworkflow) 

---

## <a name='fields'>Supported properties:</a> 

* Path : Absolute path with file name to jpg file
* DateTimeTaken : When the photo was taken (in local time or utc)
* Latitude: in degrees north. (-90 .. +90)
* Longitude: in degrees east. (-180 .. + 180)
* Tags: aka Keywords/Categories/VirtualAlbum (Since 0.6.0)
* Title: Short text used as caption 
* Description: Longer text, may have more than one line
* Rating: 5=best .. 1=worst or 0/null unknown

Note: A complete, up to date list can be found in <strike>[IMetaApi.java](https://github.com/k3b/APhotoManager/blob/FDroid/fotolib2/src/main/java/de/k3b/media/IMetaApi.java)</strike> [IPhotoProperties.java](https://github.com/k3b/APhotoManager/blob/FDroid/fotolib2/src/main/java/de/k3b/media/IPhotoProperties.java)

Note: In [Image-View](https://github.com/k3b/AndroFotoFinder/wiki/Image-View) menu command **details** you can see the image properties (Exif, IPTC, XMP, ICC)

Note: Use [Edit photo properties (exif)](Exif-Edit) to edit the properties of one or more photos.

## <a name='standards'>Exif, xmp and iptc:</a> 

There are different standards to store properties for jpg images

* [jpg exif segment](https://en.wikipedia.org/wiki/Exif)
  * Android can read and write the EXIF standard elements.
  * Since version 0.6.1 APhotoManager can read and write non-standard EXIF elements for tags, title, description, rating
* [jpg iptc segment](https://en.wikipedia.org/wiki/International_Press_Telecommunications_Council) 
  * not nativly supported by android. 
  * APhotoManager read support since version 0.6.1
  * Currently there is no android library to write properties in iptc format inside jpg files
* [xmp format](https://en.wikipedia.org/wiki/Extensible_Metadata_Platform) 
  * not nativly supported by android. 
  * may be embedded in jpg files
    * APhotoManager can read this since version 0.6.1
    * Currently there is no android library to write properties in xmp format inside jpg files
  * may be stored in seperate [external sidecar files](https://en.wikipedia.org/wiki/Sidecar_file)
    * APhotoManager can read and write this since version 0.6.0
* csv format compatible with [ExifTool](https://en.wikipedia.org/wiki/ExifTool) is used for mass update of several images (importing/exporting) 
  * for details see [pc android photo properties sync](https://github.com/k3b/AndroFotoFinder/wiki/sync).

## <a name='Mapping'>Mapping:</a> 

Since there are different standard/non-standard fields where photo properties can be stored
the APhotoManager fields are mapped to EXIF, iptc and/or xmp fields. 

## <a name='Details'>Mapping Details:</a> 

* Read Precedence: EXIF - XMP-file - EXIF(extended) - XMP-jpg - iptc
  * The first non empty value is used. If EXIF.DateTimeTaken(1) is empty the value from XMP-file.DateTimeTaken(2) is used.
  * The number in brackets is the read precedence
* Rule: Fields that APhotoManager can write over fields that it can read but not write
* Rule: Standard fields over non-standard fields
* Note: The complete up to date mapping can be found in [apmJpg2xmp.args](https://github.com/k3b/APhotoManager/blob/master/fotolib2/src/test/resources/de/k3b/media/apmJpg2xmp.args)	

![](https://raw.githubusercontent.com/k3b/APhotoManager/master/wiki/png/metadata.png)
    	
Generated on Wed Apr 03 12:11:53 CEST 2019 with fotolib2/src/tests/de.k3b.media.MediaMappingTests

**de.k3b.media.PhotoPropertiesCsvItem**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FilePath | .SourceFile | 
| DateTimeTaken | XMP-exif.DateTimeOriginal | photoshop.DateCreated | XMP-xmp.CreateDate | 
| Latitude | XMP-exif.GPSLatitude | 
| Longitude | XMP-exif.GPSLongitude | 
| Title | XMP-dc.title | 
| Description | XMP-dc.description | 
| Tags | XMP-dc.subject | 
| Visibility | apm.Visibility | 
| Rating | XMP-xmp.Rating | 

**de.k3b.media.PhotoPropertiesImageReader**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DateTimeTaken | ExifSubIFD.DATETIME_ORIGINAL | ExternalXmp.DateTimeTaken | InternalXmp.DateTimeTaken | 
| Latitude | ExifGps.Latitude | ExternalXmp.Latitude | InternalXmp.Latitude | 
| Longitude | ExifGps.Longitude | ExternalXmp.Longitude | InternalXmp.Longitude | 
| Title | ExternalXmp.Title | Exif.XPTITLE | IptcDirectory.TAG_HEADLINE | InternalXmp.Title | 
| Description | Exif.IMAGE_DESCRIPTION | ExternalXmp.Description | Exif.XPCOMMENT | Exif.USER_COMMENT | JpegComment.COMMENT | InternalXmp.Description | Iptc.CAPTION | 
| Tags | ExternalXmp.Tags | Exif.XPKEYWORDS | Iptc.KEYWORDS | InternalXmp.Tags | 
| Visibility | Exif.XPKEYWORDS(PRIVATE) | ExternalXmp.apm.Visibility | InternalXmp.apm.Visibility | 
| Rating | ExternalXmp.Rating | Exif.RATING | InternalXmp.Rating | 

**de.k3b.media.ExifInterfaceEx**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DateTimeTaken | Exif.DATETIME_ORIGINAL | Exif.DATETIME | xmp.DateTimeTaken | 
| Latitude | Exif.Latitude | xmp.Latitude | 
| Longitude | Exif.Longitude | xmp.Longitude | 
| Title | xmp.Title | Exif.XPTITLE | 
| Description | Exif.IMAGE_DESCRIPTION | xmp.Description | Exif.XPSUBJECT | Exif.XPCOMMENT | Exif.USER_COMMENT | 
| Tags | xmp.Tags | Exif.XPKEYWORDS | 
| Visibility | Exif.XPKEYWORDS(PRIVATE)='PUBLIC' | xmp.apm.visibility| Rating | xmp.Rating | Exif.XPRATING | 

**de.k3b.media.PhotoPropertiesXmpSegment**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DateTimeTaken | XMP-xmp.CreateDate | photoshop.DateCreated | XMP-exif.DateTimeOriginal | MicrosoftPhoto.DateAcquired | Iptc4xmpCore.DateCreatedIptcXmp | 
| Latitude | XMP-exif.GPSLatitude | 
| Longitude | XMP-exif.GPSLongitude | 
| Title | XMP-dc.title | 
| Description | XMP-dc.description | 
| Tags | XMP-dc.subject | MicrosoftPhoto.LastKeywordXMP | MicrosoftPhoto.LastKeywordIPTC | 
| Visibility | apm.Visibility | 
| Rating | XMP-xmp.Rating | 

