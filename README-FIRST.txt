DOUGLAS MAYAKA MBOGA FARM MANAGEMENT SYSTEM
INSTALLABLE PWA PACKAGE — VERSION 1.1

CONTENTS
- index.html: the farm management application
- douglas-mayaka-photo.jpg: portrait used on the login screen
- manifest.webmanifest: installable app details
- sw.js: offline app shell cache
- icons/: application icons

IMPORTANT
This package is a Progressive Web App (PWA). To install it as an app on Android and Windows, publish the extracted folder to a secure HTTPS website. Service workers and install prompts do not work from a file:// address.

ANDROID
1. Publish the folder to an HTTPS host (for example, GitHub Pages).
2. Open the website in Chrome.
3. Use the browser menu and choose Install app / Add to Home screen.
4. Launch the installed app from your home screen.

WINDOWS 10/11
1. Open the HTTPS website in Microsoft Edge or Chrome.
2. Select the Install icon in the address bar, or browser menu > Apps > Install this site as an app.
3. Launch it from Start menu.

LOCAL PREVIEW
You can double-click index.html to preview the interface, but offline PWA installation is only enabled when served over HTTPS (or localhost).

DATA
Farm records are stored in the browser's local IndexedDB database on each device. Android and laptop data are separate; this package does not synchronize devices. Export backups regularly from Reports & Backup.

LOGIN
The first time you open the app, create your administrator username and password. Keep them private. Do not use the same password as your email or banking account.

LOGIN PHOTO: Your supplied portrait is used as a full-screen background on the login page. Keep douglas-mayaka-photo.jpg in the same folder as index.html.
