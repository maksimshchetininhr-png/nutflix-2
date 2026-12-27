# Nutflix for Android TV

Two independent Android TV and Google TV apps. Install either one or both. Each has its own update channel and local data. You can leave the original Nutflix installed. Its watch history and list stay in the original app.

| App | Download | What it does | Check for updates |
| --- | --- | --- | --- |
| **Nutflix TV** | [Download APK](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/classic/Nutflix-TV.apk) · [SHA-256](classic/Nutflix-TV.apk.sha256) | FramexTV catalogue, search, watchlist and playback | Open **Settings** at the top right or press **Menu**, then choose **Check for updates**. In 1.0.0 the button shows **N**. |
| **Nutflix Movy** | [Download APK](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/movy/Nutflix-Movy.apk) · [SHA-256](movy/Nutflix-Movy.apk.sha256) | Experimental Movy website player with three test titles and a browser | Choose **Check for updates** on the home screen. From 1.0.1 you can also press **Menu** there. |

## Install from USB

**[Download the USB starter ZIP with both apps](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-USB.zip)**

The starter ZIP contains version 1.0.0 of each app so you can test the first online update. You can also download the same starter APKs separately for [Nutflix TV](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-TV.apk) and [Nutflix Movy](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-Movy.apk). For a fresh install with the latest version, use the links in the table above.

1. Use Android TV or Google TV running Android 6 or later. Update Android System WebView if available. Internet access is needed for the catalogues and updates.
2. Copy the APK files to a USB drive. If using the USB ZIP, extract it first.
3. Open an APK in the TV file manager, allow installation from that file manager if prompted, then choose **Install**. Repeat for the other app.
4. Look for the green **TV** and coral **Movy** icons.

## Update on the TV

Open the update control in the app you want to update. Choose **Download update** if offered. If Android asks, enable **Allow from this source** for that app, return to the app and confirm **Update** in the Android installer. Each app needs its own permission. You can turn it off again after installation.

The updater checks the package ID, newer version code, file size, SHA-256 digest and signing certificate. Each feed points to an APK at a specific Git commit. The installed version is shown when there is no newer build.

## Movy compatibility

Choose a test title to check whether video advances for ten seconds. Press **OK** to play or pause, **Left / Right** to seek and **Back** to return to the launcher.

**Browse Movy** in 1.0.2 opens the catalogue grid. Update from the Movy launcher first if you installed the USB starter.

- Use the arrows to move the white outline and **OK** to open a title. On the title page press **OK** for Play, or move down to seasons and episodes.
- Press **Back** to close the player or go back a page. On the grid, move up to reach filters and navigation.
- For a control that is hard to reach, press **Menu** while browsing. Move the red pointer with the arrows and press **OK** to tap. Press **Menu** again or **Back** to leave pointer mode.

The remote controls work without a Febbox token. Treat any session token as a private credential.

Playback varies by title, provider, network and WebView version. An HTTP 403 means the provider refused the request. A working update check does not establish that a video server is available.

## Release information

- Nutflix TV uses [the classic feed](classic/update.json) and package `tv.nutflix.classic`.
- Nutflix Movy uses [the Movy feed](movy/update.json) and package `tv.nutflix.movy`.
- Movy 1.0.2 adds remote navigation, selection highlighting and an optional pointer to Browse.
- Version 1.0.1 adds a gear to the TV Settings button and a Menu shortcut for Movy updates.
