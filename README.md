# Nutflix for Android TV

Three independent Android TV and Google TV apps. Install any or all of them. Each has its own update channel and local data. You can leave the original Nutflix installed. Its watch history and list stay in the original app.

| App | Download | What it does | Check for updates |
| --- | --- | --- | --- |
| **Nutflix TV** | [Download APK](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/classic/Nutflix-TV.apk) · [SHA-256](classic/Nutflix-TV.apk.sha256) | FramexTV catalogue, search, watchlist and playback | Open **Settings** at the top right or press **Menu**, then choose **Check for updates**. In 1.0.0 the button shows **N**. |
| **Nutflix Movy** | [Download APK](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/movy/Nutflix-Movy.apk) · [SHA-256](movy/Nutflix-Movy.apk.sha256) | Movy catalogue, search and saved titles | Hold **OK**, select **Updates** and press **OK**. In versions 1.0.0–1.0.2, select **Check for updates** below the three preview titles. |
| **Nutflix Beam** | [Download APK](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/beam/Nutflix-Beam.apk) · [SHA-256](beam/Nutflix-Beam.apk.sha256) | Cinemeta catalogue, search and saved titles with the Beamcube player | Select **Updates** in the top row and press **OK**. |

## Install from USB

**[Download the USB starter ZIP with Nutflix TV and Nutflix Movy](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-USB.zip)**

Nutflix Beam has its own [USB ZIP](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-Beam-USB.zip) with instructions for the remote.

The starter ZIP contains version 1.0.0 of Nutflix TV and Nutflix Movy so you can test the first online update. You can also download the same starter APKs separately for [Nutflix TV](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-TV.apk) and [Nutflix Movy](https://raw.githubusercontent.com/maksimshchetininhr-png/nutflix-2/main/usb/Nutflix-Movy.apk). For a fresh install with the latest version, use the links in the table above.

1. Use Android TV or Google TV running Android 6 or later. Update Android System WebView if available. Internet access is needed for the catalogues and updates.
2. Copy the APK files to a USB drive. If using the USB ZIP, extract it first.
3. Open an APK in the TV file manager, allow installation from that file manager if prompted, then choose **Install**. Repeat for each app you want.
4. Look for the green **TV** and coral **Movy** icons.

## Update on the TV

Open the update control in the app you want to update. Choose **Download update** if offered. If Android asks, enable **Allow from this source** for that app, return to the app and confirm **Update** in the Android installer. Each app needs its own permission. You can turn it off again after installation.

The updater checks the package ID, newer version code, file size, SHA-256 digest and signing certificate. Each feed points to an APK at a specific Git commit. The installed version is shown when there is no newer build.

## Nutflix Movy remote controls

Version 1.0.3 opens directly in **Browse**. The tabs have their own row above the catalogue and hide during playback. A coral line marks the current section. A white highlight shows what **OK** will open.

| Action | Remote |
| --- | --- |
| Reach the top row | Hold **OK** while browsing, or press **Up** from the top row of posters through the filters to the tabs. |
| Switch sections | Use **Left / Right** to highlight **Home**, **Browse**, **Search**, **Bookmarks** or **More**. Press **OK** to open. |
| Return without switching | Press **Down** or **Back** from the tabs. |
| Find a film or series | Choose **Search**, spell the title with the arrows and **OK**, then choose **Search**. The first result is selected when it loads. Choose **TV keyboard** to use the Android keyboard instead. |
| Save a title | On the title page, move **Right** from **Play** until you reach **Library**, open it and choose **Plan to watch**. **Bookmarks** opens the same Movy Library. |
| Use a pointer | Select **Pointer** or press the remote's **Menu** button. Move with arrows and click with **OK**. **Back** returns to arrow navigation. |
| Watch | On a title press **OK** for Play or move down to seasons and episodes. During playback press **OK** to play or pause and **Left / Right** to seek. Press **Up** for subtitles or **Down** for the player controls. |
| Download a video | During playback, press **Down**, then **Up** to highlight the top-right **Download** button. Press **OK**. You can also select **Download** beside **Play** on the title page when available. |
| Choose a file on the TV | Press **Up / Down** to choose a file or folder and **OK** to open it. Check the episode and filename, then confirm **Download**. The Downloads screen opens automatically. **Back** returns to the previous page or player. |
| Check a download | Hold **OK** while browsing, select **Downloads** beside **Updates** and press **OK**. You’ll see bytes received, a percentage when available, and any pause or failure reason. **Menu** refreshes the list. |
| Play a saved file | Select an episode marked **On this TV** and press **OK**. Use **OK** to play or pause and **Left / Right** to seek. **Back** returns to Downloads. |
| Return | Press **Back** to close the player or go back a page. Back at the first page exits the app. |

Download only files you have permission to save. File availability depends on the provider. If the file list fails to open, press **OK** to retry or **Menu** to open the link in a browser on the TV. A queued transfer is waiting to start.

In 1.0.9, **Checking** means Android accepted a request and Movy is waiting for its status. If it still has no report after 15 seconds, it shows **Status unknown**. Press **Menu** to refresh before submitting another request. The header shows free space when the TV reports it.

Movy saves new videos directly in **Download** with a **Nutflix -** filename prefix. It also checks the previous **Download / Nutflix** folder. The TV may call this folder **Downloads**. Movy only counts accessible files it can open and recognize as video. If Android supplies an expected file size, Movy checks it too. Whether a file plays depends on the TV’s supported formats.

The remote controls work without a Febbox token. Treat any session token as a private credential.

Playback varies by title, provider, network and WebView version. An HTTP 403 means the provider refused the request. A working update check does not establish that a video server is available.

## Release information

- Nutflix TV uses [the classic feed](classic/update.json) and package `tv.nutflix.classic`.
- Nutflix Movy uses [the Movy feed](movy/update.json) and package `tv.nutflix.movy`.
- Nutflix Beam uses [the Beam feed](beam/update.json) and package `tv.nutflix.beam`.
- Beam 1.0.1 opens the player menus from the remote. During playback press **Up** for subtitles or **Down** for quality and controls.
- Movy 1.0.9 fixes missing queue entries while Android is assigning a file path and shows free space on the TV.
- Movy 1.0.8 adds a Downloads tab with progress, storage checks, error details and local playback.
- Movy 1.0.7 lets you open file choices on the TV with the player’s Download button or the pointer.
- Movy 1.0.6 closes a playing video with a single **Back** instead of shrinking it into the corner.
- Movy 1.0.5 adds an on-screen search keyboard, selects the first result and opens subtitles and player controls from the remote.
- Movy 1.0.4 removes “Skip to content” from the TV app so it cannot cover Search or take keyboard focus.
- Movy 1.0.3 starts in Browse and replaces the floating controls with a fixed top row.
- Movy 1.0.2 adds remote navigation, selection highlighting and an optional pointer to Browse.
- Version 1.0.1 adds a gear to the TV Settings button and a Menu shortcut for Movy updates.
