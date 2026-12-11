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
2. **Choose a tag** → type `v1.0.0` → **Create new tag**.
3. Release title: `1.0.0` (the site shows this as the version).
4. Drag in **`release/CCDI-Varsity.apk`** from this folder (the Prototype v2 build,
   already renamed). Wait for the upload to finish.
5. Click **Publish release**.

Open https://ccdivarsityapp-project.github.io/CCDI-Varsity-Conditioning-App-Download-Site/ (it can take a few minutes the first time).
The version, size and date under the button come from the release.

---

## Shipping an update

1. Build the new APK and rename it to **`CCDI-Varsity.apk`** (same name every time).
2. **Releases → Draft a new release**, new tag (`v1.1.0`, …), title the version number.
3. Attach the APK and publish.

The site picks up the newest release automatically.

Always raise `android.versionCode` in the app's `app.json` for each build, or Android
won't install it over the old version.

**About version numbers:** the public release is called **1.0.0**, but the app was built as
`2.0.0` (Prototype v2; the earlier build was only a test). The app never shows its version on
screen, so users won't see the difference. Don't change `version` in `app.json` back to 1.x:
over-the-air updates are matched to that number (`runtimeVersion: appVersion`), so phones with
this build would stop getting fixes. Raise it the next time you need a new APK anyway. Small JS-only fixes can go out through EAS Update
instead, with no new APK needed.

---

## Notes
- The page warns iPhone visitors that the app is Android only.
- If the GitHub API can't be reached (limit: 60 requests/hour per visitor), the page shows the
  fallback version and size from the settings block at the top of `index.html`. The button
  still works.
