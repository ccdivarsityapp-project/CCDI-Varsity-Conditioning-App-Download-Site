# CCDI Varsity — APK download site

A one-page site where athletes, coaches and admins download the Android app.
Hosted free on **GitHub Pages**, so there's no domain to buy:

**https://ccdivarsityapp-project.github.io/CCDI-Varsity-Conditioning-App-Download-Site/**

This is a separate **public** repo, so the app's source code repo stays private.
The APK (~146 MB) is too big to keep in the repo (GitHub's limit is 100 MB per file),
so it goes in a **GitHub Release** instead (limit 2 GB per file). The download button always
points at the newest release, so updating the app never requires editing the website.

---

## One-time setup

Signed in to GitHub as **ccdivarsityapp-project**:

### 1. Create the repo
1. Click **+ → New repository**.
2. Name it **`CCDI-Varsity-Conditioning-App-Download-Site`**. Set it to **Public**.
   Leave "Add a README" **unchecked**. (Done.)
3. Click **Create repository**.

### 2. Upload the website files
Either push this folder with git (it's already a git repo with one commit):

```
git remote add origin https://github.com/ccdivarsityapp-project/CCDI-Varsity-Conditioning-App-Download-Site.git
git push -u origin main
```

or, on the repo page, click **uploading an existing file** and drag in `index.html`,
`README.md`, `.gitignore` and the `assets` folder. **Don't upload the `release` folder.**

### 3. Check GitHub Pages is on
Go to **Settings → Pages**. Source should be **Deploy from a branch**, branch **main**,
folder **/ (root)**, then **Save**.

### 4. Upload the APK as a release
1. On the repo page, click **Releases → Create a new release**.
2. **Choose a tag** → type `v2.0.0` → **Create new tag**.
3. Release title: `2.0.0` (the site shows this as the version).
4. Drag in **`release/CCDI-Conditioning-App.apk`** from this folder (the Prototype v2 APK,
   already renamed). Wait for the upload to finish.
5. Tick **Set as a pre-release** (the app hasn't been through the final defense yet).
6. Click **Publish release**.

Open https://ccdivarsityapp-project.github.io/CCDI-Varsity-Conditioning-App-Download-Site/ (it can take a few minutes the first time).
The version, size and date under the button come from the release, and a yellow
**Pre-release** badge shows while the release is marked as one.

---

## After the final defense

1. **Releases** → the `2.0.0` release → **Edit** (pencil icon).
2. Untick **Set as a pre-release**, tick **Set as the latest release**, then **Update release**.
3. In `index.html`, change `fallbackPrerelease: true` to `false` (only used if GitHub's API
   can't be reached).

The badge disappears on its own; the download link doesn't change.

---

## Shipping an update

1. Build the new APK and rename it to **`CCDI-Conditioning-App.apk`** (same name every time).
2. **Releases → Draft a new release**, new tag (`v2.1.0`, …), title the version number.
   Tick **Set as a pre-release** if it's still being tested.
3. Attach the APK and publish.
4. In `index.html`, update `fallbackTag`, `fallbackVersion`, `fallbackSizeMB`, `fallbackDate`
   and `fallbackSha256` to match. (Optional: they're only used if GitHub's API can't be
   reached.) Get the SHA-256 with `certutil -hashfile CCDI-Conditioning-App.apk SHA256`.

The site picks up the newest release automatically, whether or not it's a pre-release.

Bump `version` and `android.versionCode` in the app's `app.json` for each build, or Android
won't install it over the old version. Small JS-only fixes can go out through EAS Update
instead, with no new APK needed.

---

## Screenshots

Put phone screenshots (portrait PNG or JPG) in the `screenshots` folder and list them in the
`screenshots` setting near the top of `index.html`:

```js
screenshots: [
  { src: "screenshots/login.png", caption: "Sign in" },
  { src: "screenshots/athlete-home.png", caption: "Athlete home" },
],
```

The first two also appear in phone frames at the top of the page. With an empty list, the
Screenshots section is hidden and the top shows the app icon instead.

---

## Notes
- The QR code (`assets/qr.svg`) opens this site's address. Regenerate it if the address changes.
- The page warns iPhone visitors that the app is Android only.
- If the GitHub API can't be reached (limit: 60 requests/hour per visitor), the page shows the
  fallback version and size from the settings block at the top of `index.html`. The button
  still works.
