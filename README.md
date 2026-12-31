# Bachpan Cassette Player<img src="logo.png" width="140" alt="Bachpan Cassette Player logo">

A free, offline-first media player project by Bhopendra Singh Gautam (@bsgautam), inspired by cassette nostalgia.

**Early-development prototype.** Our goal is a lightweight Flutter media player for Windows and Android, with an original graphite, cream, orange and mint interface, dark/light/system themes, smooth controls and broad local media compatibility. Contributions are welcome.

## Try the working browser proof
Download [portable.html](portable.html) from this repository and open it in a modern Chromium browser. No installation or internet required after downloading. Select your own local audio or video. Browser codec support varies. The proof features play/pause, seeking, volume/mute, session recent files, fullscreen and theme selection. Actual Web Audio gain reaches 200%; default is 100%, and higher values may clip or be loud. This is not a native app and does not include LibVLC.

## Flutter source snapshot
[Flutter source snapshot](flutter-prototype.zip) is the initial v0.1.0 source archive, not a ready-to-install application. Extract it to inspect the prototype:

| Path within the archive | Purpose |
| --- | --- |
| `lib/main.dart` | Flutter app, player state and interface |
| `pubspec.yaml` | Flutter dependencies and original logo asset |
| `test/widget_test.dart` | Clock-formatting and basic interface/theme tests |
| `portable/index.html` | Self-contained browser prototype |
| `portable/test-player.cjs` | Browser smoke-test development harness; needs a local browser configuration, Playwright and a generated test fixture |
| `README.md`, `THIRD_PARTY.md`, `LICENSE` | Build notes and licensing boundaries |

The snapshot uses Flutter 3.50.4 and platform media playback (`video_player`, `video_player_win`). It does not include generated Android or Windows project scaffolding, an APK, an EXE, or compiled codec binaries. Native volume is 0–100% in this snapshot. Native compilation, real-device playback, and dependency/license verification are separate gates; this public repository does not provide a verified native installer.

For development, extract the archive, provision Flutter and the required platform toolchain, generate the desired platform scaffolding, then run `flutter pub get`, `flutter analyze`, and `flutter test`. The browser proof can be tried independently without Flutter.

## Roadmap
- Generate and verify Windows and Android platform scaffolding and builds.
- Evaluate native decoder approaches and review applicable source, license and third-party notice obligations before redistribution.
- Test real-device playback and codec compatibility, accessibility, keyboard/controller controls, media list persistence, and error handling.
- Set up automated tests and publish verified builds, not dummy releases.

## Contribute
Read [CONTRIBUTING.md](CONTRIBUTING.md), open an issue first for substantial changes, then submit a pull request. Bug reports, accessibility and UI improvements, media backend expertise, and tests are especially welcome.

## Licensing
Original project source code is MIT-licensed. The Bachpan Cassette Player name and logo are project branding, not a grant of trademark rights. Third-party packages and codecs retain their own licenses; this repository bundles no codec binaries, copied media, or paid components. Native package redistribution details will be reviewed when actual builds are produced.

© 2026 Bhopendra Singh Gautam (original project work only).
