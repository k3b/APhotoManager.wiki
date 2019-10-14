Generated on Wed Dec 27 20:24:28 CET 2017 with fotolib2/src/tests/de.k3b.media.MediaMappingTests

**de.k3b.media.MediaCsvItem**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FilePath | .SourceFile | 
| DateTimeTaken | XMP-exif.DateTimeOriginal | photoshop.DateCreated | XMP-xmp.CreateDate | 
| Latitude | XMP-exif.GPSLatitude | 
| Longitude | XMP-exif.GPSLongitude | 
| Title | XMP-dc.title | 
| Description | XMP-dc.description | 
| Tags | XMP-dc.subject | 
| Rating | XMP-xmp.Rating | 
| Visibility | apm.Visibility | 

**de.k3b.media.ImageMetaReader**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DateTimeTaken | ExifSubIFD.DATETIME_ORIGINAL | ExternalXmp.DateTimeTaken | InternalXmp.DateTimeTaken | 
| Latitude | ExifGps.Latitude | ExternalXmp.Latitude | InternalXmp.Latitude | 
| Longitude | ExifGps.Longitude | ExternalXmp.Longitude | InternalXmp.Longitude | 
| Title | ExternalXmp.Title | Exif.XPTITLE | IptcDirectory.TAG_HEADLINE | InternalXmp.Title | 
| Description | Exif.IMAGE_DESCRIPTION | ExternalXmp.Description | Exif.XPCOMMENT | Exif.USER_COMMENT | JpegComment.COMMENT | InternalXmp.Description | Iptc.CAPTION | 
| Tags | ExternalXmp.Tags | Exif.XPKEYWORDS | Iptc.KEYWORDS | InternalXmp.Tags | 
| Rating | ExternalXmp.Rating | Exif.RATING | InternalXmp.Rating | 
| Visibility | Exif.XPKEYWORDS(PRIVATE) | ExternalXmp.apm.Visibility | InternalXmp.apm.Visibility | 

**de.k3b.media.ExifInterfaceEx**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DateTimeTaken | Exif.DATETIME_ORIGINAL | Exif.DATETIME | xmp.DateTimeTaken | 
| Latitude | Exif.Latitude | xmp.Latitude | 
| Longitude | Exif.Longitude | xmp.Longitude | 
| Title | xmp.Title | Exif.XPTITLE | 
| Description | Exif.IMAGE_DESCRIPTION | xmp.Description | Exif.XPSUBJECT | Exif.XPCOMMENT | Exif.USER_COMMENT | 
| Tags | xmp.Tags | Exif.XPKEYWORDS | 
| Rating | xmp.Rating | Exif.XPRATING | 
| Visibility | Exif.XPKEYWORDS(PRIVATE)='PUBLIC' | xmp.apm.visibility

**de.k3b.media.MediaXmpSegment**

| property | #1 | #2 | #3 | #4 | #5 | #6 | #7 | #8 | #9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DateTimeTaken | XMP-xmp.CreateDate | photoshop.DateCreated | XMP-exif.DateTimeOriginal | MicrosoftPhoto.DateAcquired | 
| Latitude | XMP-exif.GPSLatitude | 
| Longitude | XMP-exif.GPSLongitude | 
| Title | XMP-dc.title | 
| Description | XMP-dc.description | 
| Tags | XMP-dc.subject | MicrosoftPhoto.LastKeywordXMP | MicrosoftPhoto.LastKeywordIPTC | 
| Rating | XMP-xmp.Rating | 
| Visibility | apm.Visibility | 
