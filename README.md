<p align="center">
  <img src="./assets/icon.svg" alt="FragmentedFox" width="160">
</p>

# FragmentedFox for Android

FragmentedFox is a private, independent fork of the Firefox ESR browser for Android from [Fragmented Visions](https://github.com/FragmentedVisions). It removes telemetry, studies, sponsored content, and unneeded background connections, and ships under its own name, icons, and signing key.

> This repository hosts the official Android APK releases for GitHub app stores (such as Komi Store and Obtainium). The full source code, build workflows, and documentation live in [FragmentedVisions/FragmentedFox](https://github.com/FragmentedVisions/FragmentedFox).

> FragmentedFox is not affiliated with, endorsed by, or sponsored by Mozilla. Firefox and the Firefox logo are trademarks of the Mozilla Foundation. This project is built from Mozilla's open source code, which is available under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/).

## Highlights

- **No telemetry or remote control:** Telemetry, data reporting, studies, and Mozilla's remote experiments are off or compiled out, and crash report sending is off by default.
- **No sponsored content or promos:** Sponsored tiles, Pocket stories, and VPN / pin / Focus promos are removed.
- **Fewer background connections:** Captive portal and connectivity checks, link prefetching, look-ahead connections, DNS prefetch, and Google Safe Browsing are off. WebRTC is compiled out.
- **Safer connections:** HTTPS-Only mode is on, encrypted DNS (Quad9) is enabled by default, and TLS 1.2 only uses forward-secret authenticated ciphers.
- **Strong tracking protection:** Strict mode by default, fingerprinting protection in every tab, and tracking parameters stripped from URLs.
- **Removed from the Android app:** Mozilla VPN, Adjust, Firebase, Play Integrity, Sentry, page summarizer, Google Lens, Firefox Labs, Play Store review prompt, and marketing attribution code.
- **Independent identity:** Own name, icons, application ID (`com.fragmentedvisions.fragmentedfox`), and signing key. First run optionally offers to install uBlock Origin and Privacy Badger.

## Source & Documentation

- **Source code:** [FragmentedVisions/FragmentedFox](https://github.com/FragmentedVisions/FragmentedFox)
- **Build status & changelog:** [status.md](https://github.com/FragmentedVisions/FragmentedFox/blob/Stable-Main/fragmentedfox-docs/status.md)
- **Full list of changes:** [changes.md](https://github.com/FragmentedVisions/FragmentedFox/blob/Stable-Main/fragmentedfox-docs/changes.md)
- **Removed components:** [removed.md](https://github.com/FragmentedVisions/FragmentedFox/blob/Stable-Main/fragmentedfox-docs/removed.md)
- **Signing & verification:** [signing.md](https://github.com/FragmentedVisions/FragmentedFox/blob/Stable-Main/fragmentedfox-docs/signing.md)
