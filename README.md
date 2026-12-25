# MOVY

**Your movies, shows and live TV — all in one beautiful place.**

MOVY is a media player for Android. It plays *your own* subscriptions: add your provider in the first-run setup and your live channels, movies and series are organized into one fast, modern app for Android phones and tablets.

> MOVY ships with no content and no providers. You bring your own subscription; MOVY gives it a better home.

![MOVY on phone and tablet](screenshots/banner.png)

## Download

### Phone & tablet

**[⬇ Download MOVY-6.2.85.apk](https://github.com/wolf1306/movy/releases/download/v6.2.85/MOVY-6.2.85.apk)** (Android 7.0+, ~38 MB with software decoding)

### Android TV

**[⬇ Download MOVY-TV-3.31.apk](https://github.com/wolf1306/movy/releases/download/tv-v3.31/MOVY-TV-3.31.apk)** (Android TV / Google TV, Android 7.0+, ~40 MB)

> **Downloader code: `1033142`** — open the Downloader app on your TV and enter this code to install MOVY TV directly.

MOVY TV is a separate app built for the big screen and your remote — full-screen featured hero, fast universal search, live TV with guide, Sports with your teams, and Continue Watching on your TV home screen. It installs beside the phone/tablet app and updates itself in the app, just like MOVY.

Or browse all versions on the [Releases](https://github.com/wolf1306/movy/releases) page. MOVY checks for updates by itself and offers the new version in the app.

## Updating with Obtainium

MOVY phone/tablet and MOVY TV share this one repository, so add it **twice** in Obtainium — once per app — with these filters so each entry only ever sees its own releases:

**Phone & tablet**
- Source URL: `https://github.com/wolf1306/movy`
- Filter release titles by regular expression: `^MOVY [0-9]`
- Filter APKs by regular expression: `^MOVY-[0-9].*\.apk$`
- Release tags look like `v6.2.53`; APKs look like `MOVY-6.2.85.apk`. The digit right after `MOVY-` keeps every `MOVY-TV-…` build out.

**Android TV**
- Source URL: `https://github.com/wolf1306/movy`
- Filter release titles by regular expression: `^MOVY TV`
- Filter APKs by regular expression: `^MOVY-TV-.*\.apk$`
- Release tags look like `tv-v3.31`; APKs look like `MOVY-TV-3.31.apk`.

Leave "Include prereleases" off — every MOVY release here is a stable release. Both apps also check for updates by themselves in the app, so Obtainium is optional.


## Screenshots

| Phone | Tablet |
| --- | --- |
| ![Home](screenshots/phone-home.png) | ![Home on tablet](screenshots/tablet-home.png) |

## License — authorization required

© MOVY is my original work (Michael Sayed), all rights reserved. MOVY is **not open source**.

You're welcome to download and use the official MOVY apps for your own personal use with your own provider. But using, copying, forking, modifying, rebranding, redistributing, or creating derivative works from MOVY or this repository requires my **prior written authorization**.

See [LICENSE](LICENSE) for the full terms.
