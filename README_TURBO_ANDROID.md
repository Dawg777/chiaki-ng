# Chiaki-ng Turbo Android

Unofficial Android test build tuned for PS5 Remote Play on the Honor Pad V9 (Dimensity 8350).

## Quality target

- PS5 Remote Play source: 1920 x 1080
- Frame rate: 60 fps
- Decoder: Android hardware HEVC/H.265
- Default Remote Play bitrate: 45,000 Kbit/s
- User-selectable ceiling: 50,000 Kbit/s
- APK ABI: arm64-v8a
- Android target SDK: 35
- 16 KB native page-size compatibility retained

The PS5 Remote Play source is 1080p60. The tablet scales that source to its higher-resolution display; this build does not claim native 1440p from the console.

## Network setup

For best results, connect the PS5 to the router by Ethernet and put the tablet on clean 5 GHz or Wi-Fi 6. Start at 45,000 Kbit/s. If the stream stutters or shows loss, try 35,000 Kbit/s. Use 50,000 Kbit/s only when 45,000 is stable.

## Build artifact

The GitHub Actions workflow `.github/workflows/build-android-turbo.yml` builds a debug-signed APK. Open the successful workflow run and download the artifact named `chiaki-ng-turbo-honor-v9-apk`.

The APK is named `chiaki-ng-turbo-honor-v9-arm64-debug.apk` and uses the application ID `com.metallic.chiaki.turbo`, allowing it to be installed alongside the original package.

## Scope

This first test build isolates Remote Play quality, decoder latency, frame pacing and stability. Direct YouTube/TikTok broadcasting is intentionally excluded until 1080p60 Remote Play is verified on the target tablet. Simultaneous capture and hardware encoding adds thermal load and can hide the source of playback stutter.

## Licence

This fork remains subject to the repository's AGPL/OpenSSL licensing terms. Distribute the corresponding modified source with any distributed APK.
