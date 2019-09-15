<h1>A Photo Manager</h1>
mit &#39;A Photo Map&#39; und &#39;AndroFotoFinder&#39;

* <img src="https://img.shields.io/github/release/k3b/APhotoManager.svg?maxAge=3600" />
* [<img src="uptodown.png" alt="available on upToDown store" height="82" width="324">](https://a-photo-manager.de.uptodown.com/android) [<img src="fdroid.png" alt="available on F-Droid app store" height="82" width="324">](https://f-droid.org/app/de.k3b.android.androFotoFinder) 
* [<img src="https://img.shields.io/github/license/k3b/APhotoManager.svg"></img>](https://github.com/k3b/APhotoManager/blob/master/LICENSE)

Verwalte lokale Photos: Suchen/Kopieren/Exif bearbeiten/Gallerie/Landkarte.

## Merkmale :

* Frei, opensource, keine Werbung oder Nutzer-Verfolgung (user tracking)
* Verfügbar in [f-droid](https://f-droid.org/) (aber nicht in google play store).
* [Übersetzungen](https://crowdin.com/project/AndroFotoFinder): &nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/ar-home">ar</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/de-home">de</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/home"   >en</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/it-home">it</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/fr-home">fr</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/ja-home">ja</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/nl-Home">nl</a>,&nbsp;pl,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/pt-home">pt</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/ro-home">ro</a>,&nbsp;ru&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/tr-home">tr</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/uk-home">uk</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/zh-CN-home">zh-CN</a>,&nbsp;<a href="https://github.com/k3b/APhotoManager/wiki/zh-TW-home">zh-TW</a>
	* [![Crowdin](https://d322cqt584bo4o.cloudfront.net/androFotoFinder/localized.svg)](https://crowdin.com/project/androFotoFinder)<a href="https://github.com/k3b/APhotoManager/issues/21">Help us to translate into other languages.</a>
	
<ul>
     <li> <a href='https://github.com/k3b/APhotoManager/wiki/Filter-View'>
		Schnelle Suche</a> per 
		<a href='https://github.com/k3b/APhotoManager/wiki/Tags'>
		Tags(Suchbegriffe)</a>, 
		<a href='https://github.com/k3b/APhotoManager/wiki/Folder-Picker'>
		Datei(unter)ordner</a>, Datum, 
		<a href='https://github.com/k3b/APhotoManager/wiki/example-geosearch'>
		Geo-Daten</a>, Titel, Bewertung, ...
</li><li>Anzeige in 
		<a href='https://github.com/k3b/APhotoManager/wiki/Gallery-View'>
		Gallerie</a> oder 
		<a href='https://github.com/k3b/APhotoManager/wiki/geographic-map'>
		Landkarte</a> (Openstreetmap)
</li><li><a href='https://github.com/k3b/APhotoManager/wiki/Image-View'>
		Photoansicht</a> mit stufenloser Vergrößerung (Zoom), links/rechts wischen für nächstes/vorheriges Bild.
</li><li>Eingebaute Dateiverwaltung für Bilder: Suchen, Sorieren, Kopieren, Löschen, Teilen/Senden, ... .
</li><li><a href='https://github.com/k3b/AndroFotoFinder/wiki/Exif-Edit'>
		Exif-Daten bearbeiten</a>: Datum, Titel, Beschreibung, 
		<a href='https://github.com/k3b/APhotoManager/wiki/Tags'>
		Tags(Suchbegriffe)</a>, 
		Geo, Bewerung, ....
</li><li>Optional <a href='https://github.com/k3b/AndroFotoFinder/wiki/AutoProcessing>autoprocessing</a>: Photos können beim Kopieren/Verschieben automatisch umbenannt und mit Tags, Geo, Title, ... versehen werden.
</li><li>Bilder als "Privat" markieren und so für andere Bild programme unsichtbar machen. 
</li><li>Im <a href='https://github.com/k3b/APhotoManager/wiki/AppPinning>geschützen/fixieren Modus</a> sind potentiell gefährliche Aktionen (Kopieren, Löschen, Verschieben, Bildauswahl ändern, ...) nicht möglich. So kann das Gerät gefahrlos einem dritten übergeben werden.
</li><li>Verwaltet große Bildersammlungen (20000+ Bilder in 1000+ Ordnern)
</li><li>Funktioniert auch ohne vorherigem Media-Scan (Android native media content-provider).
</li><li>Erweiterter Media-Scanner für Bilder: Exif, IPTC, XMP.
</li></ul>

## Android Berechtigungen :

<ul>
     <li>INTERNET: Download Landkarten von Openstreetmap.
</li><li>ACCESS_NETWORK_STATE und ACCESS_WIFI_STATE: Feststellen ob wifi/internet verfügbar ist für Landkarten download.
</li><li>WRITE_EXTERNAL_STORAGE Zwichenspeichern von Landkarten und Dateioperationen mit Bildern.
</li><li>READ_LOGS Speichere Programmabsturz-Infos in lokaler Textdatei.
</li></ul>

## Details :

  <ul>
    <li>
    <a href="https://github.com/k3b/APhotoManager/wiki/Filter-View">Bilder finden</a>, per
      <ul>
         <li>Schnellsuche in Dateipfad, Dateiname, Bildtitel, Bildbeschreibung, Tags(Suchbegriffe) mit Platzhaltern </li>
		<li>Ordner (mit hirachischer
        <a href="https://github.com/k3b/APhotoManager/wiki/Folder-Picker">Ordnerauswahl</a>)</li>
        <li>Ordner/Dateinamen mit Platzhaltern</li>
        <li>Datum, Bewertung</li>
		<li>Enthaltene/nicht enthaltene <a href='https://github.com/k3b/APhotoManager/wiki/Tags'>Tags(Suchbegriffe)</a> mit Platzhaltern </li>
        <li>Gebiet auf einer
        <a href="https://github.com/k3b/APhotoManager/wiki/example-geosearch">Landkarte</a> (für Bilder mit Gps-Exif-Infos)</li>
      </ul>
    </li>
    <li>Ergebnisanzeige in
    <a href="https://github.com/k3b/APhotoManager/wiki/Gallery-View">Galerie-Ansicht</a>
      <ul>
        <li>Unterstützung für Mehrfach-Auswahl</li>
        <li>Dateiverarbeitung zum Kopieren, Verschieben, Löschen, Senden, Exif-Geo und <a href='https://github.com/k3b/APhotoManager/wiki/Tags'>Tags(Suchbegriffe)</a> Ändern</li>
      </ul>
    </li>
    <li>
    <a href="https://github.com/k3b/APhotoManager/wiki/Image-View">Foto-Ansicht</a> mit
      <ul>
        <li>stufenloser Vergrößerung (Zoom)</li>
        <li>links/rechts wischen für nächstes/vorheriges Bild</li>
        <li>Anzeige für erweiterte Bildinformationen (Exif, IPTC, XMP, ICC)</li>
        <li>zum Kopieren, Verschieben, Löschen, Umbenennen, Teilen/Senden von Bildern, Exif-Geo und <a href='https://github.com/k3b/APhotoManager/wiki/Tags'>Tags(Suchbegriffe)</a> ändern</li>
      </ul>
    </li>
    <li>Die
    <a href="https://github.com/k3b/APhotoManager/wiki/geographic-map">geografische Karte</a> zeigt Marker an den Orten, an denen
    Fotos aufgenommen wurden</li>
    <li>Änderungen an den Photo Properties (Exif-Geo, <a href='https://github.com/k3b/APhotoManager/wiki/Tags'>Tags(Suchbegriffe)</a>, Pfad, Dateiname, ...) können
    zwischen MS-Windows-Pc und Android übertragen werden .
    Details siehe <a href="https://github.com/k3b/APhotoManager/wiki/sync">Sync between Android and PC</a>.</li>
    <li>Alle Dateioperationen
      <ul>
        <li>aktualisieren auch die Android-Mediandatenbank</li>
        <li>erhalten das Dateidatum (falls Android dies unterstützt)</li>
        <li>aktualisiert auch Xmp-Filialdateien</li>
      </ul>
    </li>
  </ul>
  <br />
 