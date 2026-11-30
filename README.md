# VerseLock

Offline Quran reader for Android. The complete text, 114 surahs and 6,236 verses, inside a 17 MB APK that does not request internet permission.

This repository hosts the official download page and the signed APK release.

**Site:** https://17652159787qindie.github.io/verselock/

## What this is

- A static download page, six languages (English, Indonesian, Arabic, Urdu, Turkish, French), no build step, no trackers, no external fonts or scripts.
- The Android application itself is closed-source at this stage. Only the signed package is distributed here.

## What the app does

| Feature | Detail |
|---|---|
| Full text | 114 surahs, 6,236 verses, local SQLite database |
| Offline | No `INTERNET` permission in the manifest |
| Search | Arabic orthography normalised, diacritic tolerant |
| Bookmarks | Verse level, stored locally |
| Qibla | Bearing computed on device |
| Prayer times | Calculated offline, optional adhan reminder |
| Skins | Eight, with a real dark reading surface |

## What it does not have

- No recitation audio
- No word-by-word breakdown or tafsir
- Prayer times are astronomical calculations, not a local mosque timetable

These limits are stated on the download page as well, so nobody discovers them after installing.

## Download

Latest: `v1.3.0`, 17.2 MB, `minSdk 26` (Android 8.0).

See [Releases](https://github.com/17652159787QINDIE/verselock/releases).

SHA-256 of `VerseLock-1.3.0.apk`:

```
95143493b2bd0544f56e9e2deeb439b58caf8996664f00dfc6f853e09c2086de
```

## Privacy

The app collects nothing and has no network capability. The website sets no cookies and loads no third-party resources. See [privacy.html](privacy.html).

## Licence of the text

The Quranic text is not owned by this project and is not for sale. Only the visual skins are paid. Translation content remains the property of its respective publisher.

## Issues

Report problems at [Issues](https://github.com/17652159787QINDIE/verselock/issues).
