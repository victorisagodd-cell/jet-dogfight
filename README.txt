JET DOGFIGHT PWA FIX

Upload/replace these files in the ROOT of the existing jet-dogfight GitHub repository:
index.html
manifest.webmanifest
sw.js
icon-192.png
icon-512.png

Keep all five files together in the repository root. You can leave icon.svg and README.txt there.
After committing, wait for GitHub Pages to update. On the phone, remove the old home-screen shortcut, open the HTTPS game URL in Chrome, wait briefly, then check the Chrome menu for "Install app". If it still only says "Install and create shortcut", reload the site and check that both PNG icons and manifest.webmanifest are present in the repository root.
