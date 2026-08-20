# Colorized Mangas Extension for Mihon

A complete Mihon (Tachiyomi) extension for reading colorized manga from colorizedmangas.com

## Features

- Browse 85+ colorized manga series
- Read 127,000+ full-color HD pages
- Search functionality
- Popular and latest feeds
- Full chapter support

## Installation

1. Download the latest APK from [Releases](../../releases)
2. On your Android phone, open Mihon
3. Go to: Browse → Extensions → Install Local Extension
4. Select the APK file
5. Enjoy!

## Building

This project uses GitHub Actions for automated builds. Every push triggers an automatic build that creates an APK ready for installation.

### Manual Build (if needed)

```bash
./gradlew assembleDebug
```

APK will be generated at: `app/build/outputs/apk/debug/app-debug.apk`

## Requirements

- Mihon 0.9.5 or higher
- Android 5.0 (API 21) or higher

## License

This extension is for personal use with the Mihon application.
