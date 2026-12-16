# Bakery Khata – Android app (APK)

This folder turns your Bakery Khata web app into a real Android app.
Everything works offline and your data is saved inside the app on the phone.

## Easiest way: build the APK on GitHub (no programs to install)

You need a PC (or a phone in "Desktop site" mode) and a free GitHub account.

1. Go to **github.com**, sign in, and tap **New repository**.
   Name it `bakery-khata`, choose **Private**, and tap **Create repository**.
2. On the new repository page tap **uploading an existing file**.
3. Unzip this folder on your PC. Open it, select **everything inside**
   (the folders `www`, `assets`, `.github` and the files `package.json`,
   `capacitor.config.json`, `debug.keystore`, `README.md`, `.gitignore`)
   and drag them into the GitHub page.
   Make sure the `.github` folder is included, then tap **Commit changes**.
4. Open the **Actions** tab. Tap **Build Android APK**, then **Run workflow**.
   (It may already be running because of your upload.) Wait 5 to 10 minutes
   until you see a green tick.
5. Open the finished run. At the bottom, under **Artifacts**, download
   **bakery-khata-apk**. Unzip it. Inside is **app-debug.apk**.
6. Send `app-debug.apk` to your phone (USB cable, Google Drive, WhatsApp or email).
7. On the phone tap the file and install it. If Android asks, allow
   **Install unknown apps** for the app you opened it from.
   Play Protect may show a warning because the app is not from the Play Store.
   Tap **Install anyway**. This is normal.

## Move your data from the web version into the app

1. In the **web version**: tap **Backup** → **Copy backup** (or **Save backup file**).
2. Send that text or file to the phone (for example WhatsApp to yourself).
3. In the **new app**: tap **Backup**. Paste the text into **Restore** (or choose
   the file) and tap **Restore** twice.

The app and the web version keep separate data, so do this once.

## Backups inside the app

**Backup** has two buttons:
- **Save to phone**: saves a file to Documents / Bakery Khata Backup. Some newer
  Android versions do not allow this. If it says so, use the next button.
- **Share backup**: opens the share list. Send it to WhatsApp, Gmail or save it
  to Google Drive.

Back up often. If you **uninstall the app or clear its data, everything in it is erased.**

## Updating the app later

Replace `www/index.html` with the newer version and upload it to the same GitHub
repository. Run **Build Android APK** again and install the new APK **over the old
one**. Your data stays, because every build uses the same signing key
(`debug.keystore`). Keep the repository **private** and do not delete that file.

## Build on your own computer instead (Android Studio)

1. Install Node.js 20 and Android Studio.
2. In this folder run: `npm install`, then `npx cap add android`,
   then `npx cap sync android`.
3. Run `npx cap open android`. In Android Studio choose
   **Build → Build APK(s)**.

## Putting it on the Play Store

This is a debug build, good for your own phone and your helpers.
For the Play Store you need a Google Play developer account and a signed
release build (AAB). Ask me and I will prepare that.
