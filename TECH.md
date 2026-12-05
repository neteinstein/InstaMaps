# InstaMaps: technical details

Everything about how InstaMaps is built: the pipeline, building from source, architecture,
storage and security, and the release process. For what the app does and how to use it, see the
[README](README.md).

## Contents

- [Pipeline](#pipeline)
- [Building from source](#building-from-source)
- [Architecture](#architecture)
- [Storage, keys and security](#storage-keys-and-security)
- [In-app updates](#in-app-updates)
- [Releases](#releases)
- [Development](#development)
- [License notes](#license-notes)

## Pipeline

1. **Share target**: an `ACTION_SEND` intent filter (`text/plain`) puts InstaMaps in the OS share
   sheet for any app, including Instagram and TikTok.
2. **Download**: the shared link is resolved and the video is downloaded on-device with yt-dlp
   (via `youtubedl-android`), capped at 480p to keep the download small and decoding fast. For
   Instagram links, the saved login session (see [Instagram session](#instagram-session)) is
   attached to the download to improve reliability against anonymous-request rate limiting.
3. **Frame extraction**: `MediaMetadataRetriever` pulls keyframes from the video every couple of
   seconds (`OPTION_CLOSEST_SYNC` + `getScaledFrameAtTime`, so it never decodes a full-resolution
   frame or walks P/B-frames).
4. **OCR + entity extraction**: each frame goes through on-device Google ML Kit (Text Recognition,
   then Entity Extraction) to pull out addresses, place names, and location text.
5. **Location resolution**: all collected text (caption + OCR) is sent to the Gemini Flash API,
   which identifies every place the video is actually about. That's usually just one, but a caption
   or OCR pass often surfaces more (the featured spot, a mentioned neighborhood, a chain's other
   locations), ranked most-to-least likely.
6. **Pick & deep link**: the results screen lists every match found (name, address, and its own
   "Open in Google Maps" button), scrollable if there's more than one. Picking one fires a
   `https://www.google.com/maps/search/?api=1&query=...` deep link at the Google Maps app (falling
   back to a browser if Maps isn't installed).

The whole pipeline runs in a `WorkManager` background job, so it keeps running after the user
backgrounds the app to go back to Instagram/TikTok. A notification fires once a place is found,
naming the top match (plus "+N more" if the video turned up several) and deep-linking straight into
Maps for it when tapped. Staying in the app shows every match to choose from.

Failures (download error, no location found, network hiccup) surface a **Retry** button that
re-runs the exact same video. An Instagram login wall surfaces a dedicated "Log in to Instagram"
prompt that retries the same video automatically once a session is saved, or anonymously via
"Not now".

## Building from source

Requirements:

- JDK 17
- Android SDK (compile/target SDK 36, min SDK 27)
- An Android 8.1+ (API 27) device or emulator

```bash
git clone https://github.com/neteinstein/InstaMaps.git
cd InstaMaps
./gradlew assembleDebug
./gradlew installDebug   # with a device/emulator connected
```

No build-time secrets file is required: the project compiles on a clean checkout with no extra
configuration. The Gemini API key is entered in the app at runtime, not at build time.

## Architecture

Kotlin, Jetpack Compose (Material 3), MVVM, Coroutines, Koin DI, one Gradle module per feature,
and Clean Architecture layering (`domain`/`data`/`presentation`/`di`) within each module.

| Area | Modules |
|---|---|
| App shell | `app` (composition root, `MainActivity`, share-target intent handling) |
| Features | `feature:share`, `feature:videoprocessing`, `feature:geocoding`, `feature:maps`, `feature:history`, `feature:settings`, `feature:permissions`, `feature:instagramauth` |
| Core | `core:common`, `core:designsystem`, `core:settings`, `core:permissions`, `core:instagramauth`, `core:history`, `core:update` |

- [`agents.md`](agents.md) has the full module map, tech stack, and development/testing
  standards.
- [`docs/architecture/architecture-diagram.html`](docs/architecture/architecture-diagram.html) is
  an interactive module diagram (download and open it in a browser).

### Tech stack

| | |
|---|---|
| Language | Kotlin, JVM target 17 |
| UI | Jetpack Compose, Material 3 (dynamic color on Android 12+) |
| DI | Koin |
| Concurrency | Kotlin Coroutines, `StateFlow` |
| Background work | WorkManager (`CoroutineWorker`, expedited) |
| Video download | yt-dlp via `youtubedl-android` |
| Frames | `MediaMetadataRetriever` |
| OCR | ML Kit Text Recognition + Entity Extraction (on-device) |
| Location resolution | Gemini Flash REST API (`gemini-flash-latest`) over `HttpURLConnection` + `org.json` |
| Persistence | Jetpack DataStore Preferences |
| Lint / coverage | ktlint, Kover |

## Storage, keys and security

### Gemini API key

- Stored on-device with Jetpack DataStore Preferences (`core:settings`).
- Included in Android's automatic app backup, so it carries over to a user's other devices or a
  reinstall without re-entering it.
- Sent only to Google's Gemini API, directly from the device.
- **Validation**: Save always persists the key, then checks it with a `GET` against Gemini's
  `v1beta/models` (`models.list`) endpoint rather than `generateContent`, so checking a key costs
  no generation quota. The button shows a spinner, then turns green (valid) or red (rejected). Red
  is a warning only: the key was already saved.

### Instagram session

- Logging in uses a real `WebView` pointed at Instagram's own login page. InstaMaps never sees the
  password; it only detects the `sessionid` cookie Instagram sets once login succeeds.
- The cookie is encrypted on-device with an AndroidKeystore-backed AES-256-GCM key
  (`core:instagramauth`) and stored separately from the Gemini key.
- It's deliberately **excluded** from backup and device transfer
  (`app/src/main/res/xml/data_extraction_rules.xml`, `full_backup_content.xml`). A restored copy on
  another device, where the Keystore key doesn't exist, would leave an undecryptable session
  behind.
- yt-dlp failures map to "authentication required" only when the source URL is actually an
  Instagram host, so a TikTok failure is never blamed on a missing Instagram login.

### Readiness gate

If the Gemini key or a required runtime permission (`POST_NOTIFICATIONS` on Android 13+) is
missing, `MainActivity` shows the onboarding screen (`feature:permissions`) instead of the main
screen. It's re-evaluated on every resume, so revoking a permission later brings it back.

### History

The last 50 shared links and their resolved places are stored as JSON in their own DataStore file
(`core:history`).

## In-app updates

**Settings → Update to latest** calls the unauthenticated
`GET /repos/neteinstein/InstaMaps/releases/latest` GitHub API, compares versions numerically
per segment, downloads the APK asset to the app cache and hands it to the system Package Installer
through a `FileProvider` URI.

- Installing requires Android's per-app "install unknown apps" permission. If it isn't granted,
  the app shows a banner that deep-links to that system setting instead of downloading.
- After the update installs, a manifest-declared receiver for `ACTION_MY_PACKAGE_REPLACED` deletes
  the downloaded APK from the cache.

## Releases

Every push to `main` (every merged PR) triggers [`.github/workflows/release.yml`](.github/workflows/release.yml).
It re-validates the merged commit (`ktlintCheck`, `test`), builds a signed release APK, and
publishes it as a GitHub Release tagged `v1.0.<run number>` with auto-generated release notes. The
APK asset is renamed to `InstaMaps_version<version>.apk` (dots replaced with underscores, e.g.
`InstaMaps_version1_0_42.apk`), and its SHA-1 checksum is prepended to the release notes.

The workflow requires these repository secrets (**Settings → Secrets and variables → Actions**),
all used only for signing the release APK:

| Secret              | Value                                                                               |
|---------------------|-------------------------------------------------------------------------------------|
| `KEYSTORE_BASE64`   | Your signing keystore, base64-encoded (e.g. `base64 -i release.keystore \| pbcopy`) |
| `KEYSTORE_PASSWORD` | Keystore password                                                                   |
| `KEY_ALIAS`         | Alias of the signing key inside the keystore                                        |
| `KEY_PASSWORD`      | Password for that key alias                                                         |

All four are required. The workflow fails fast with a clear error if any are missing, rather than
publishing an unsigned or non-functional release. Local `./gradlew assembleRelease` builds don't
need any of this: they fall back to debug signing (see `app/build.gradle.kts`).

Pull requests run [`.github/workflows/pr_checks.yml`](.github/workflows/pr_checks.yml): ktlint,
compile, unit tests and a merged Kover coverage report.

## Development

```bash
./gradlew assembleDebug                      # build
./gradlew test                               # unit tests
./gradlew ktlintCheck                        # lint (ktlintFormat to fix)
./gradlew koverXmlReport koverHtmlReport     # merged coverage report
```

See [`agents.md`](agents.md) for coding standards and testing expectations, and the PR template
for what to include in a pull request (description, how to test).

### README media

The README screenshots (`docs/screenshots/`) were captured on a Pixel emulator from the real
Compose screens with placeholder data. The demo video and its autoplay GIF (`docs/media/`) were
made with [/brag](https://github.com/latent-spaces/brag).

## License notes

InstaMaps is licensed under the [GNU GPL v3](LICENSE). It bundles `youtubedl-android` (yt-dlp),
which is GPL-3.0 licensed; that copyleft obligation extends to this project.
