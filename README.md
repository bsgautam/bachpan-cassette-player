# Bachpan Cassette Player<img src="logo.png" width="140" alt="Bachpan Cassette Player logo">

A free, offline-first media player project by Bhopendra Singh Gautam (@bsgautam), inspired by cassette nostalgia.

**Early-development prototype.** Our goal is a lightweight Flutter media player for Windows and Android, with an original graphite, cream, orange and mint interface, dark/light/system themes, smooth controls and broad local media compatibility. Contributions are welcome.

## Try the working browser proof
Download [portable.html](portable.html) from this repository and open it in a modern Chromium browser. No installation or internet required after downloading. Select your own local audio or video. Browser codec support varies. The proof features play/pause, seeking, volume/mute, session recent files, fullscreen and theme selection. Actual Web Audio gain reaches 200%; default is 100%, and higher values may clip or be loud. This is not a native app and does not include LibVLC.

## Flutter prototype
[Flutter source snapshot](flutter-prototype.zip) contains initial app code and dependency manifest. Flutter 3.50.4 was selected; platform builds are not yet verified or packaged. The proposed native path uses Android platform playback and Windows Media Foundation rather than distributing unreviewed codec binaries. Native volume remains 0–100% pending a real 200% native amplification backend.

## Roadmap
- Generate and verify Windows and Android platform scaffolding and builds.
- Evaluate LibVLC integration and preserve its applicable license/third-party notices before redistribution.
- Test real-device playback and codec compatibility, accessibility, keyboard/controller controls, media list persistence, and error handling.
- Set up automated tests and publish verified builds, not dummy releases.

## Contribute
Read [CONTRIBUTING.md](CONTRIBUTING.md), open an issue first for substantial changes, then submit a pull request. Bug reports, accessibility and UI improvements, media backend expertise, and tests are especially welcome.

## Licensing
Original project source code is MIT-licensed. The Bachpan Cassette Player name and logo are project branding, not a grant of trademark rights. Third-party packages and codecs retain their own licenses; this repository bundles no codec binaries, copied media, or paid components. Native package redistribution details will be reviewed when actual builds are produced.

© 2026 Bhopendra Singh Gautam (original project work only).
