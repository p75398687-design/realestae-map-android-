# Real Estate Map — Android starter project

A simple native Android Java app using OpenStreetMap tiles through osmdroid.

## Features
- OpenStreetMap map centered on Salem, Tamil Nadu
- Sample house, land and commercial listings with map markers
- Search by property title, type or area
- Minimum and maximum price filtering
- Add a property with title, type, address, price, owner phone, optional photo URL and coordinates
- Property details, phone dialer hand-off and OpenStreetMap location link

## Open in Android Studio
1. Extract this ZIP.
2. In Android Studio choose **Open** and select the `RealEstateMapAndroid` folder.
3. Allow Gradle sync and install the Android SDK 35 platform if Android Studio requests it.
4. Connect an Android phone with USB debugging enabled, or start an emulator.
5. Press **Run**.

## Notes
- Internet is required to load OpenStreetMap map tiles.
- Sample properties are demonstration data. Replace their details and coordinates with verified listings.
- Properties added during a session are held in memory and will reset when the app process is closed. Persistent database storage, image upload, map-based coordinate picking and an owner/admin login are not included in this starter version.
- The photo URL is stored/displayed as a link; this starter does not download or render the image.
- For public deployment, follow OpenStreetMap tile usage policy and provide appropriate attribution. Do not run bulk tile downloads.
