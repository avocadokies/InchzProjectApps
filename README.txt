INCHZ PCS - PHONE APP LAUNCHER (free)
======================================

What this is
------------
A small "launcher" website that turns the INCHZ Project Control System into an
app icon on iPhone and Android. Tapping the icon opens the live system
(Apps Script web app). Nothing is stored here - all data stays in your Google
Sheet / Drive, and every update you deploy appears on phones immediately.

Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png,
       icon-maskable-512.png, apple-touch-icon.png, favicon.png

STEP 1 - Put it online for free (GitHub Pages, about 5 minutes)
----------------------------------------------------------------
1. Go to github.com and create a free account (use the company email).
2. Click "+"  ->  "New repository".
   - Repository name:  inchz-pcs
   - Choose "Public" (GitHub Pages is free for public repositories; the
     launcher contains no company data, only the logo and the app link).
   - Click "Create repository".
3. On the new repository page click "uploading an existing file".
   Drag in ALL the files from this folder (not the folder itself),
   then click "Commit changes".
4. Go to Settings  ->  Pages.
   - Source: "Deploy from a branch"
   - Branch: "main", folder "/ (root)"  ->  Save.
5. Wait 1-2 minutes. Your app link appears at the top of the Pages screen,
   e.g.  https://YOUR-NAME.github.io/inchz-pcs/

STEP 2 - Install on phones
--------------------------
iPhone / iPad:  open the link in SAFARI  ->  Share  ->  Add to Home Screen  ->  Add
Android:        open the link in CHROME  ->  "Install app" button
                (or the three-dot menu  ->  Install app / Add to Home screen)

Send the link to your team (WhatsApp / email) and they do the same.

If you ever change the web app link
-----------------------------------
Only if you create a brand-new deployment (new /exec link): open index.html,
change the line   var APP_URL = '...';   to the new link, and upload it again.
Normal updates ("Manage deployments -> New version") keep the same link, so
nothing needs to change here.

Note
----
Access works exactly as it does in the browser: if the web app asks for a
Google sign-in in the browser, it will ask the first time from the icon too.
