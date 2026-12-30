DOUGLAS MAYAKA MBOGA FARM - LOGIN + PWA CORRECTION

Included files:
- manifest.webmanifest
- sw.js
- icons/icon-192.png
- icons/icon-512.png
- login-style-fix.css

IMPORTANT: The current index.html already contains the portrait image element:
<img class="login-photo" src="douglas-mayaka-photo.jpg" ...>
It is currently hidden by its CSS. This stylesheet makes it visible as a circular portrait above the login details and refines the responsive login panel.

UPLOAD/REPLACE these files in the ROOT of the GitHub repository:
1. manifest.webmanifest
2. sw.js
3. login-style-fix.css
4. the entire icons folder (both PNG files)

ONE SMALL INDEX.HTML CHANGE IS REQUIRED:
Inside the <head> section, immediately after the existing manifest link, add:
<link rel="stylesheet" href="login-style-fix.css">

Do not delete or replace index.html, douglas-mayaka-photo.jpg, or any existing farm application code.

After committing the changes, wait for GitHub Pages deployment to finish. Then open the app in Chrome and refresh it. If an old version remains cached, close the app, open the site in Chrome, and reload once online so the updated service worker can activate.

PWA NOTE: First load/install requires internet. Offline use requires one successful online load and the service worker to finish caching the app shell. Test offline operation after updating.
