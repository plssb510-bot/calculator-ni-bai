# Scientific Calculator — PWA project

This folder is a complete, installable web app: `index.html`, `manifest.json`,
real PNG icons, and a service worker (`sw.js`). It's set up this way (instead
of one single file) specifically so that tools like PWABuilder can find and
read the manifest — that only works when it's a real file at a real URL, not
a data: URI.

## 1. Host it somewhere (pick one, both are free)

**GitHub Pages**
1. Create a new GitHub repository.
2. Upload all the files in this folder to the repo root (keep the file names
   exactly as they are).
3. In the repo settings, open **Pages**, set the source to your main branch,
   root folder, and save.
4. GitHub gives you a URL like `https://yourname.github.io/your-repo/`.

**Netlify (drag-and-drop, no account setup needed for a quick test)**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. Netlify gives you a live URL like `https://random-name.netlify.app`.

Either way, open the URL afterward and check that `yoursite.com/manifest.json`
loads as JSON in the browser — that confirms PWABuilder will be able to read it.

## 2. Build the APK

1. Go to https://www.pwabuilder.com
2. Paste your hosted URL (from step 1) and click **Start**.
3. This time the report card should show your calculator's name and icon
   correctly (no more "Missing Name").
4. Click **Package For Stores** → **Android**.
5. Choose **Generate signed package** if you just want to install it on your
   own phone, or **unsigned** if you plan to sign it yourself later for the
   Play Store.
6. Download the `.apk` file it gives you.

## 3. Install it

Transfer the `.apk` to an Android phone (or open the download link there
directly) and tap it. You may need to allow "install from unknown sources"
the first time.
