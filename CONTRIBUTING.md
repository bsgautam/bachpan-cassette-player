# Contributing

Thank you for helping develop Bachpan Cassette Player. Fork the repo, create a short descriptive branch, then submit a pull request with a clear description and test evidence. No direct write access is required.

- Do not upload private media, credentials, API keys, binaries or copyrighted media.
- Use original or explicitly redistribution-authorized assets; identify license and origin for third-party code and media.
- Keep the browser proof independent of the native prototype: `portable.html` must still open offline on its own, and `flutter-prototype.zip` is a development source snapshot, not an installer.
- Prefer readable source and useful comments that explain non-obvious behavior or invariants. Avoid hand-editing embedded Base64 image data or adding duplicate build archives.
- Maintain offline-first local file playback, accessible keyboard controls, responsive UI and trustworthy codec claims.
- Test both light and dark appearance. For browser proof changes, test local media opening, pause, seek, mute and actual gain.
- The included browser harness requires local Playwright/browser configuration and an original generated test fixture. Do not copy private media or machine-specific paths into new tests; use platform-independent configuration where practical.
- Native Flutter changes should include platform/build details and test results; mention what you could not verify.
- Keep pull requests focused and respectful. Report security issues privately through the repository's security reporting feature when available, rather than publishing sensitive details.
