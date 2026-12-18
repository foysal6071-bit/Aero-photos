# Aero Photos

A fast, native Android gallery built with **Kotlin** and **Jetpack Compose**. It organizes the photos and videos on your phone, includes a CapCut-style photo and video editor, and can optionally back up your library at original quality to a **private Telegram channel** that only you can access.

> App label: **Photos** · Package: `com.lite.gallery` · Version `2.1.0` · Min SDK 26 (Android 8.0) · Target SDK 35

---

## Features

### Library and browsing
- Shows all photos and videos on the device (via MediaStore) and picks up new ones automatically
- You can also add items with the system Photo Picker. These are copied into the app's own storage.
- Lazy-loaded grid with **2–5 columns** (default 3), changed by pinch gesture or in Settings
- Photos are grouped by day (Today, Yesterday, then dates)
- Long-press then drag to select multiple items, with edge auto-scroll. Tap a day header to select that whole day, or use **Select all**.
- Bulk actions: Share, Favorite, Archive, Lock, Delete
- Full-screen viewer with swipe navigation
  - Pinch or double-tap zoom on photos and videos, with rotate gesture on photos
  - Built-in video player (Media3 / ExoPlayer) with playback speed, **Listen** (audio-only) mode, rotate to landscape and a control lock
  - Videos resume where you left off
- Viewer actions: Favorite, Add to album, Edit, Share, Save to device, Delete

### Organization
- **Favorites**, **Albums**, **Archive**, **Trash** (restorable), plus smart collections such as Screenshots, Camera, Videos and Recently Added
- **Collage**: pick 2–6 photos and create a collage
- Pin your favorite collections to the top of the Collections tab
- **People**: on-device face detection (ML Kit) and face matching (MobileFaceNet / TensorFlow Lite) group your photos by person, and you can name each person. Scanning runs in the background when new photos appear and is skipped when the battery is low. Everything stays on the phone.
- **Search** by file name or date text, with filters for Photos, Videos, Favorites and Screenshots, and a recent-searches list

### Privacy and security
- **App lock** with a **PIN, password or pattern**. While it is on, the app is hidden from the recent-apps screen and screenshots are blocked (`FLAG_SECURE`). Repeated wrong attempts trigger a temporary lockout.
- **Locked folder** protected by its own separate PIN. Locked items are hidden from the main grid and search, and are **never backed up**.
- PIN, password and pattern are never stored in plain text. They are saved as salted PBKDF2-HMAC-SHA256 hashes (100,000 iterations). These hashes, the Telegram API hash and your phone number are kept in AndroidX `EncryptedSharedPreferences` (AES-256). If the Android Keystore is unavailable on a device, the app falls back to regular private preferences.
- The app has no ads and no servers of its own. The only network use is the Telegram backup you choose to turn on.

### Photo editor
Tools: **Crop** (Free, Original and fixed ratios) · **Draw** (brush size, 10-color palette) · **Eraser** · **Text** (move, resize, bold, color) · **Size** (percentage resize) · **Rotate** (left, right, flip horizontal, flip vertical) · Undo / Redo.
Saving creates a **new copy** named `Edited_<timestamp>` (PNG for PNG sources, JPEG 95 otherwise). The original is never changed. Very large photos are loaded at up to 3000 px on the long edge for editing.

### Video editor
A CapCut-style timeline editor powered by Media3 Transformer:
- **Trim** and **Split** the clip, and **Delete** segments
- **Crop** (Free / Original / 1:1 / 4:3 / 3:4 / 16:9 / 9:16)
- **Text** overlays that you drag, pinch to scale and rotate, with color, bold, and a start and end time for when each text is visible
- **Size** (output resolution): Original, 1080p, 720p, 480p or 360p, limited to sizes below the source resolution
- **Mute**, Undo / Redo (up to 20 steps) and cancellable export
- Export adds a **new video** and keeps the original

### Telegram backup (TDLib)
- Log in with your own Telegram account (API ID, API hash, phone number, login code, and the 2FA password if you have one). You can also tap **Skip for now** and use the app as a local gallery.
- The app creates a **private channel named "Photos Backup"**
- Uploads photos and videos at **original quality**, within Telegram's per-file size limit
- **Back up now** uploads manually and syncs albums, favorites and folders
- **Auto backup** (off by default) uploads new items automatically
  - Wi-Fi only by default, with an optional **Use mobile data** switch
  - Waits for Wi-Fi when needed and resumes by itself when it returns
- Runs as a foreground service with a progress notification, so uploads continue with the screen off
- Albums, favorites, archive and trash flags, pins and collection order are saved as a `gallery_state.json` file in the channel
- **Restore from Telegram** on a new phone: log in with the same account and the app finds the "Photos Backup" channel and offers to restore your files, albums and favorites. You can also start it later from Settings.
- Deleting a photo only moves it to Trash. The copy in Telegram stays until you choose **Delete forever**, which also removes it from the channel (done later automatically if you are offline).
- **Log out of Telegram** removes the session from the device

### Languages and themes
- English and Bangla (বাংলা), selectable in Settings or following the system language
- Light and AMOLED Dark themes (Dark is the default)

---

## Getting a Telegram API ID and hash

1. Go to <https://my.telegram.org> and sign in with your phone number.
2. Open **API development tools** and create an application.
3. Copy the **api_id** and **api_hash**.
4. In the app, enter them with your phone number, then type the code Telegram sends you.

---

## Building

### Requirements
- JDK 17
- Android Studio (recent) or Gradle 8.9+ (CI uses 8.13)
- Android SDK 35

### Local build
```bash
# Debug build installed on a connected device
gradle installDebug

# Release APK (output in app/build/outputs/apk/release/)
gradle assembleRelease
```
Or open the project in Android Studio and press **Run**.

### GitHub Actions
`.github/workflows/build.yml` builds, signs and publishes a release APK:

1. Commit the project **`.zip`** to the repository root. The workflow runs on pushes that change a `*.zip` file or the workflow itself, and it uses the most recently committed zip. You can also start it manually from **Actions → Build Release APK → Run workflow**.
2. It extracts the project, runs `gradle assembleRelease`, then aligns and signs the APK.
3. The APK is uploaded as the `aero-photos-apk` artifact and also attached to a **GitHub Release** (`v1.<run number>`) as `Aero-Photos-v1.<run number>.apk`.

**Signing:** to keep one stable key across builds (needed for in-place updates), add these repository secrets:

| Secret | Description |
| --- | --- |
| `KEYSTORE_BASE64` | Your `.jks` keystore, base64-encoded |
| `KEYSTORE_PASSWORD` | Keystore and key password |
| `KEY_ALIAS` | Key alias (defaults to `gallery`) |

Without them, the workflow generates a key and caches it between runs. That works for testing, but use your own keystore for Play Store releases. If a build fails, the workflow writes an error summary to the run page and saves `ci-logs/last-error.txt` to the repository.

> In `app/build.gradle.kts` the `release` build type falls back to the debug key. App Bundles (`bundleRelease`) are configured with ABI and density splits.

---

## Permissions

| Permission | Why |
| --- | --- |
| `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_VISUAL_USER_SELECTED` (`READ_EXTERNAL_STORAGE` on Android 12L and below) | Show your photos and videos |
| `ACCESS_MEDIA_LOCATION` | Read photo location metadata |
| `WRITE_EXTERNAL_STORAGE` (Android 10 and below) | Save files to the device |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Telegram backup and Wi-Fi checks |
| `FOREGROUND_SERVICE` (`dataSync`, `mediaPlayback`), `WAKE_LOCK` | Uploads and video playback with the screen off |
| `POST_NOTIFICATIONS` | Backup progress notification |

Deleting items that live in the phone's gallery uses Android's own system confirmation dialog.

---

## Project structure

```
app/src/main/java/com/lite/gallery/
├── MainActivity.kt          Entry point, permissions, FLAG_SECURE when app lock is on
├── GalleryApp.kt            Application class and image loader setup
├── GalleryViewModel.kt      App state and all actions
├── BackupService.kt         Foreground service for uploads
├── BackupStatus.kt          Shared backup state for the notification
├── PlaybackService.kt       Media3 session service for video playback
├── TgErrors.kt              Friendly Telegram error messages
├── Lang.kt                  English / Bangla translation layer
├── data/
│   ├── Data.kt              Room database (media and album links)
│   ├── Library.kt           MediaStore sync, import, collage, saving edits, restore
│   ├── Device.kt            Reads the phone's gallery and permissions
│   ├── Lists.kt             List building, screenshots detection, formatting helpers
│   ├── Prefs.kt             Preferences and encrypted secrets
│   ├── TgClient.kt          TDLib wrapper
│   ├── BackupTag.kt         Caption tags used to recognize backed-up files
│   ├── People.kt            Face detection and matching
│   ├── PhotoOps.kt          Photo editing operations
│   └── VideoOps.kt          Video export (Media3 Transformer)
└── ui/
    ├── Home.kt, Grid.kt     Library grid and selection
    ├── Viewer.kt, Zoom.kt, VideoResume.kt   Full-screen viewer, zoom, resume
    ├── Collections.kt, Picker.kt            Albums, pins, People, photo picker screen
    ├── Search.kt            Search and filters
    ├── PhotoEditor.kt, VideoEditor.kt, EditorKit.kt   Editors and shared editor UI
    ├── AppLock.kt           PIN / password / pattern lock
    ├── Login.kt, BackupUi.kt                Telegram login and backup screens
    ├── Settings.kt, Theme.kt, Root.kt       Settings, theming, navigation
    └── Dialogs.kt, Common.kt, Share.kt, TrText.kt   Shared components
app/src/main/assets/mobilefacenet.tflite     Face-matching model
```

## Tech stack

- Kotlin 2.0.20, Jetpack Compose (BOM 2024.09.00), Material 3
- Room 2.6.1 with KSP
- Coil 2.7.0 for images and video thumbnails
- Media3 1.4.1 (ExoPlayer, Session, Transformer, Effect)
- ML Kit Face Detection and TensorFlow Lite 2.14
- TDLib 1.8.56 (`com.github.tdlibx:td`, served through JitPack)
- AndroidX Security Crypto
- ABIs: `arm64-v8a` and `armeabi-v7a`. TDLib's native libraries make the APK a few MB larger.

---

## Known limitations

- Data from the older HTML/Capacitor version of the app is not migrated automatically
- Backup uses a normal Telegram user account (not a bot), so keep your API ID and hash private
- Restore needs the same Telegram account that created the backup channel
- Face scanning covers photos only, not videos

## Privacy

Your media stays on your device unless you log in to Telegram and back up. In that case files go only to your own private channel on Telegram's servers. Face recognition data (`people.json` and face thumbnails) is stored in the app's private storage.

## Contributing

Issues and pull requests are welcome. Please open an issue first for larger changes.

## License

Add a license of your choice here (for example MIT) before publishing.
