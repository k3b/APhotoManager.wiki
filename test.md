|             |          Grouping           ||
First Header  | Second Header | Third Header |
 ------------ | :-----------: | -----------: |
Content       |          *Long Cell*        ||
Content       |   **Cell**    |         Cell |

New section   |     More      |         Data |
And more      | With an escaped '\|'         ||  
[Prototype table]


**de.k3b.media.ExifInterfaceEx**

getDateTimeTaken: | Exif.TAG_DATETIME_ORIGINAL; | Exif.TAG_DATETIME; | xmp.DateTimeTaken; | 
getLatitude: | Exif.Latitude; | xmp.Latitude; | 





**de.k3b.media.ExifInterfaceEx**

| getDateTimeTaken: | Exif.TAG_DATETIME_ORIGINAL; | Exif.TAG_DATETIME; | xmp.DateTimeTaken; | 
| getLatitude: | Exif.Latitude; | xmp.Latitude; | 
| getLongitude: | Exif.Longitude; | xmp.Longitude; | 
| getTitle: | xmp.Title; | Exif.TAG_WIN_TITLE; | 
| getDescription: | Exif.TAG_IMAGE_DESCRIPTION; | xmp.Description; | Exif.TAG_WIN_SUBJECT; | Exif.TAG_WIN_COMMENT; | Exif.TAG_USER_COMMENT; | 
| getTags: | xmp.Tags; | Exif.TAG_WIN_KEYWORDS; | 
| getRating: | xmp.Rating; | Exif.TAG_WIN_RATING; | 

**de.k3b.media.MediaXmpSegment**

| getDateTimeTaken: | XMP-xmp.CreateDate; | photoshop.DateCreated; | XMP-exif.DateTimeOriginal; | 
| getLatitude: | XMP-exif.GPSLatitude; | 
| getLongitude: | XMP-exif.GPSLongitude; | 
| getTitle: | XMP-dc.title; | 
| getDescription: | XMP-dc.description; | 
| getTags: | XMP-dc.subject; | 
| getRating: | XMP-xmp.Rating; | 

**de.k3b.media.ImageMetaReader**

| getDateTimeTaken: | ExifIFD0Directory.TAG_DATETIME_ORIGINAL; | ExternalXmp.DateTimeTaken; | InternalXmp.DateTimeTaken; | 
| getLatitude: | ExifGps.Latitude; | ExternalXmp.Latitude; | InternalXmp.Latitude; | 
| getLongitude: | ExifGps.Longitude; | ExternalXmp.Longitude; | InternalXmp.Longitude; | 
| getTitle: | ExternalXmp.Title; | ExifDirectoryBase.TAG_WIN_TITLE; | IptcDirectory.TAG_HEADLINE; | InternalXmp.Title; | 
| getDescription: | ExifDirectoryBase.TAG_IMAGE_DESCRIPTION; | ExternalXmp.Description; | ExifDirectoryBase.TAG_WIN_COMMENT; | ExifDirectoryBase.TAG_USER_COMMENT; | JpegCommentDirectory.TAG_COMMENT; | InternalXmp.Description; | IptcDirectory.TAG_CAPTION; | 
| getTags: | ExternalXmp.Tags; | ExifDirectoryBase.TAG_WIN_KEYWORDS; | IptcDirectory.TAG_KEYWORDS; | InternalXmp.Tags; | 
| getRating: | ExternalXmp.Rating; | ExifDirectoryBase.TAG_RATING; | InternalXmp.Rating; | 

