# Steady Runway

A budget planner for anyone. It shows one number: how much is safe to spend this week.

Safe to spend this week = your balance divided by the weeks left in the current month. Your balance = income logged, minus the tax you set aside, minus spending logged, minus must-pays still unpaid this month, minus money you moved into a pot. The full balance is shown under the weekly figure.

- Works offline. Install it to the home screen from the browser menu.
- All data stays in the browser's local storage on your device. Nothing is sent anywhere.
- Back up and restore from Settings (JSON file), or download a CSV of your entries for Excel or Google Sheets.

Version 2 added spending categories with monthly totals, editing of any entry, a 4 or 8 week history chart, a forecast of how long your money lasts without new income, a tax set-aside share of each income, CSV export, search, and a weekly reminder to log spending.

Version 1.0 is the first public version number; the build counter lives here and in the code, never in the interface. It adds a second way back in when the PIN is forgotten: restoring a backup file from the lock screen, which clears the old PIN and asks for a new one. The PIN recovery code is now 12 characters, grouped XXXX-XXXX-XXXX.

Version 7 added an optional PIN lock (4 to 8 digits, with a one-time recovery code, stored only as a salted PBKDF2 hash), a Profile with name, currency, week start and number format, a reorganised Settings screen (Profile, money rules, security, backup, data, About), a Delete all data action that asks twice, and an About block with the version.

Version 6 added an encrypted backup you keep yourself: a password-protected file made in the browser with the Web Crypto API (AES-GCM, key from PBKDF2 with 310,000 iterations and a random salt). The file holds a random data key wrapped twice, once with the password and once with a 20-character recovery code, so either one opens it. Its header carries the format name, version, salt, IV and iteration count so a later version can read it. Nothing is uploaded; it is only ever a download. The plain JSON backup is unchanged.

The app was renamed from SafeSpend to Steady Runway in version 5; nothing in the stored data changed. Version 4 made the headline a weekly figure: the balance is spread over the weeks left in the month, and the full balance sits underneath it. In the last week of the month the weekly figure is the whole balance.

Version 3 added:

- Three pots on Home: must-pay bills, tax set-aside and the emergency buffer. Each shows what is in it and its target. Money in a pot is kept out of safe to spend, and you can move money in or out and change a target.
- Calm suggestions on Home when the money covers fewer weeks than you set in Settings. They are plain next steps, not warnings.
- Undo after a delete, for ten seconds, announced to screen readers.
- A clear confirm question before anything is deleted, naming the entry and its amount.
- Must-pays tick month by month, with an optional due day, so you can pay next month in advance without counting a month twice.
- Empty states that say what each page is for and what to add first.

Older data is read on first open and left in place: version 1 under `safespend.v1`, version 2 under `safespend.v2`, the current copy under `safespend.v3`. If a new version ever fails to read, the older copy is still there.

Live: https://novainclusive.github.io/safespend/ (the app is Steady Runway; the repository and address keep their old name for now, and the storage keys below are unchanged so no data moves).

Made by Nova Inclusive. See LICENSE.txt.

## Building the Android app

The APK bundles these files plus `inter-subset.woff2` inside `assets/` and serves them to a WebView from a fixed local origin, so it needs no network and holds no INTERNET permission.

- Package name: `io.novainclusive.steadyrunway` (fixed; never change it, or Android treats a new build as a different app)
- Version: `versionCode` is an integer that must go up every build (71 for 7.1, 72 for 7.2); `versionName` is the visible line (7.0, 7.1, ...)
- Signing key: `/downloads/apk/steadyrunway-release.jks`, alias `steadyrunway`, password in `/downloads/apk/keystore-password.txt`
- Certificate SHA-256 fingerprint: `19ca754a6f526d1f4dbf60e585e7deb9474ea689757cd0a349781b32a029adca`

Every future build must reuse that key. Check it with `apksigner verify --print-certs` and compare the fingerprint above before shipping; if it does not match, the build will not install over the existing app. If the key and password file are ever lost, the only way forward is one uninstall and reinstall on her phone, which loses the app's stored data unless a backup file was made first.

Build: `cd /downloads/apk && ./build.sh 70 7.0` (version code, then version name). It compiles the resources and manifest with aapt2, compiles the one Java file, dexes it with d8, aligns, and signs with the key above.

## Licensing

The app's own code is all rights reserved by Nova Inclusive; see LICENSE.txt. It is not open source.

The only third-party component is the Inter typeface, bundled as `inter-subset.woff2` and used under the SIL Open Font License 1.1. Its licence text is inside the app (Settings, About, Licenses) and in `ofl-inter.txt` in this repository.
