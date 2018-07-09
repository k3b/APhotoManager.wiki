["A Photo Manager"](https://github.com/k3b/APhotoManager/wiki) has a 
["Vault Protect-mode (Extended App Pinning)"](https://github.com/k3b/APhotoManager/wiki/AppPinning) 
that allows you to savley hand over your android phone to someone else and allow him/her to view 
only those images in [Gallery-View](Gallery-View), [Geographic-Map](https://github.com/k3b/APhotoManager/wiki/geographic-map)
and [Image-View](https://github.com/k3b/APhotoManager/wiki/Image-View) that you have chosen before. 

Since Android-5.0 (Lollipop) Appplication pinning is part of the Android operating system to lock the current app so 
that exiting the app or starting an other app is not permitted while pinning is active. 

Advanced pinning means that dangerous app-commands like edit/copy/delete/share/settings and [changing the current album or "basefilter"](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View) 
are disabled while the app is pinned.

App Pinning is also known as 

* Vault Mode
* [Screen-Pinning](https://developer.android.com/about/versions/android-5.0.html#ScreenPinning), 
* Kiosk-Mode or 
* [Lock-Task](https://developer.android.com/reference/android/app/Activity.html#startLockTask())

Example
	
* Preparatoin:
  * [Filter which photos your customer is allowed to see](https://github.com/k3b/AndroFotoFinder/wiki/Filter-View)
  * Save the filter as ["virtual album" (filter-bookmark)](Bookmarks)
* before handing over to customer: Load/open predefined ["virtual album" (filter-bookmark)](Bookmarks)
* enter "Vault Protect-mode (Extended App Pinning)"
* hand over to customer
* after receiving device back: end protect mode.

See also:
* [android-5 tutorial that demonstrates app-pinning]( https://www.cnet.com/how-to/ho-to-pin-apps-in-android-5-lollipop/).	
* [#105](https://github.com/k3b/APhotoManager/issues/105) implementation details.
