# Future Score — Downloads

Native clients for [Future Score](https://futurescoremusic.com), a digital sheet
music platform for piano, violin, guitar and contemporary repertoire.

## Download

| Platform | File | Size |
| --- | --- | --- |
| Android | [`FutureScore-1.0.0-Android.apk`](releases/latest/download/FutureScore-1.0.0-Android.apk) | 2.0 MB |
| Windows x64 | [`FutureScore-1.0.0-Windows-x64.exe`](releases/latest/download/FutureScore-1.0.0-Windows-x64.exe) | 75 MB |
| macOS Apple Silicon | [`FutureScore-1.0.0-macOS-arm64.dmg`](releases/latest/download/FutureScore-1.0.0-macOS-arm64.dmg) | 91 MB |
| macOS Intel | [`FutureScore-1.0.0-macOS-x64.dmg`](releases/latest/download/FutureScore-1.0.0-macOS-x64.dmg) | 97 MB |
| Linux x64 (AppImage) | [`future-score-1.0.0-Linux-x86_64.AppImage`](releases/latest/download/future-score-1.0.0-Linux-x86_64.AppImage) | 102 MB |
| Linux x64 (deb) | [`future-score-1.0.0-Linux-amd64.deb`](releases/latest/download/future-score-1.0.0-Linux-amd64.deb) | 71 MB |

iOS and iPadOS install from Safari: open the site, tap Share, then
**Add to Home Screen**.

## Installation

### Android

Requires Android 9 (API 28) or later. Enable installation from unknown sources,
then open the APK.

### Windows

The installer is not code-signed, so SmartScreen shows an "Unknown publisher"
warning. Click **More info**, then **Run anyway**.

### macOS

Signed ad-hoc and not notarized. On first launch macOS reports that the developer
cannot be verified: **right-click the app → Open → Open**. Alternatively, allow it
under System Settings → Privacy & Security → **Open Anyway**.

### Linux

AppImage runs without installation:

```bash
chmod +x future-score-1.0.0-Linux-x86_64.AppImage
./future-score-1.0.0-Linux-x86_64.AppImage
```

Debian package:

```bash
sudo dpkg -i future-score-1.0.0-Linux-amd64.deb
```

## Notes

- The clients open the Future Score web application in a dedicated window and
  stay in sync with the live site, so no manual updates are required.
- Authentication, payment and download flows are handled inside the app.
- Android requests only network-related permissions.

## License

Site content — sheet music, catalogue data and editorial material — remains the
property of its respective authors and of Future Score.