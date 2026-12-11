# CCDI Varsity Conditioning App: Download Site

The public download page for the **CCDI Varsity Conditioning App**, the Android app for
athletes, coaches and admins of the CCDI varsity program.

**Live site: https://ccdivarsityapp-project.github.io/CCDI-Varsity-Conditioning-App-Download-Site/**

![Preview of the download site](docs/preview.jpg)

---

## How it works

| Part | Where it lives |
|---|---|
| The web page | This repo, served free by **GitHub Pages** from the `main` branch (no domain needed) |
| The APK | Attached to a **GitHub Release** in this repo ([Releases](../../releases)) |
| The app's source code | A separate private repo |

- The APK (~146 MB) is too big to commit to the repo (GitHub's limit is 100 MB per file), so it's
  attached to a release, where the limit is 2 GB.
- The page asks GitHub's API for the **newest published release that has an APK**, pre-releases
  included. The download button, version, size, date, channel (Pre-release / Stable) and SHA-256
  all come from that release. **Publishing a new release is enough to update the site; no code
  change is needed.**
- If the API can't be reached (limit: 60 requests per hour per visitor), the page falls back to the
  values in the settings block at the top of `index.html`, and the button still works.
- iPhone and iPad visitors see a notice that the app is Android only.

## Current release

| | |
|---|---|
| Version | **2.0.0** (tag `v2.0.0`), the Prototype v2 build |
| Channel | **Pre-release** until the final defense |
| File | `CCDI-Conditioning-App.apk` · 145.5 MB |
| Requires | Android 7.0 or later (SDK 24) |
| Package | `com.ccdi.varsityapp` (versionCode 3) |
| SHA-256 | `4b0563aeab1393c708aadabb2c2d83b0c64230bb907adb326ced21d9016f9878` |

---

## Publishing a new version

1. **Build the APK.** In the app's `app.json`, raise `android.versionCode` (and `version` if it's a
   new app version), or Android won't install it over the old one. Small JavaScript-only fixes can
   go out through EAS Update instead, with no new APK.
2. **Rename the APK** to `CCDI-Conditioning-App.apk`.
3. **Releases → Draft a new release.**
   - Tag: the version with a `v`, e.g. `v2.1.0` → **Create new tag**
   - Title: the version, e.g. `2.1.0` (the site shows this as the version)
   - Drop the APK in the **"Attach binaries"** box, *not* the release notes box, and wait for
     the upload to finish
   - Optionally, write a few lines about what changed
   - Choose **Pre-release** if it's still being tested
4. **Publish release.** The site updates on its own.
5. *(Optional)* Update the fallback values in `index.html` (see below) so they match the new release.

## After the final defense

1. **Releases** → the release → **Edit** (pencil icon).
2. Under **Release label**, choose **None** instead of Pre-release. If a **Set as the latest
   release** option is shown, tick it. Then click **Update release**.
3. In `index.html`, change `fallbackPrerelease: true` to `false`.

The Pre-release badges disappear and the channel shows **Stable**. The download link doesn't change.

---

## Editing the page

Everything is in a single `index.html` with no build step. Edit it, commit to `main`, and
GitHub Pages republishes in about a minute.

### Settings

At the top of `index.html`:

| Setting | What it's for |
|---|---|
| `githubUser`, `githubRepo` | Where to look for releases |
| `apkFileName` | Expected APK name (any `.apk` in the release is accepted as a fallback) |
| `minAndroid` | Minimum Android version shown on the page |
| `fallbackTag`, `fallbackVersion`, `fallbackSizeMB`, `fallbackDate`, `fallbackPrerelease`, `fallbackSha256` | Used only if GitHub's API can't be reached |
| `screenshots` | App screenshots shown in phone frames |

To get an APK's SHA-256 on Windows:

```
certutil -hashfile CCDI-Conditioning-App.apk SHA256
```

### Screenshots

Put portrait phone screenshots in `screenshots/`, **cropped below the phone's status bar**
(clock, notifications and battery), about 720 px wide. Then list them in order:

```js
screenshots: [
  { src: "screenshots/fitness-test.jpg", caption: "Guided fitness tests" },
  { src: "screenshots/menu.jpg", caption: "Everything one tap away" },
  { src: "screenshots/dashboard.jpg", caption: "Your team at a glance" },
],
```

The first one is the front phone at the top of the page, and the second is the tilted one behind
it. All of them appear in the **Screenshots** section. With an empty list, that section is hidden
and the top of the page shows the app icon instead.

### QR code

`assets/qr.svg` encodes the live site's address and is shown to desktop visitors. If the address
ever changes, regenerate it:

```
pip install segno
python -c "import segno; segno.make('NEW-SITE-URL', error='m').save('assets/qr.svg', scale=1, border=0, dark='#0F172A', light=None, xmldecl=False)"
```

Then replace the `width`/`height` attributes on the `<svg>` tag with a `viewBox` so it scales.

---

## Repo layout

```
index.html        the whole site: markup, styles, settings and script
assets/           app icon, favicon, QR code
screenshots/      app screenshots used on the page
docs/preview.jpg  the preview image in this README
.gitignore        keeps release/ and *.apk out of the repo
```

APK files are never committed. The local `release/` folder is only a staging spot before
uploading to a GitHub Release.

---

CCDI Varsity Conditioning App · Capstone Project
