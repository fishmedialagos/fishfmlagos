FISH FM LAGOS — INSTALL FIX (upload all files, not just index.html)

WHY INSTALL DIDN'T WORK BEFORE
- The live site had only index.html. Its manifest pointed to
  icon-192.png / icon-512.png / logo.png, but those files were
  never uploaded, so they returned 404.
- There was no service worker at all, and the manifest was an
  inline data: link with start_url "../index.html" and scope "../".
- So Chrome never fired the install prompt, and the Install button
  could only show the help sheet in your screenshot.

WHAT IS IN THIS FOLDER
- index.html        (patched: real manifest link + service worker registration)
- manifest.webmanifest  (real manifest, start_url ./index.html, scope ./)
- sw.js             (service worker, caches the app shell)
- icon-192.png      (192x192, from your logo)
- icon-512.png      (512x512, from your logo)
- icon-180.png      (180x180, iPhone touch icon)

HOW TO UPLOAD (GitHub, same repo fishmedialagos/fishfmlagos)
1. Open the repo on GitHub, branch main.
2. Upload ALL 6 files above to the repo ROOT (same place as the old index.html).
   - Use "Add file > Upload files", select all 6 at once.
   - index.html will replace the old one — that is expected.
3. Commit with a message like "Fix Install as app — real manifest, icons and service worker".
4. Wait about 10 minutes for GitHub Pages to update (it caches for 10 minutes).
5. On your computer, open https://fishmedialagos.github.io/fishfmlagos/
   in Chrome or Edge, hard-refresh with Ctrl+Shift+R (Cmd+Shift+R on Mac).
6. Tap the "Install Fish FM as an app" card. Chrome should now show
   its own Install prompt. Or use the browser menu > "Install Fish FM Lagos".
   On Android Chrome, the same Install prompt should appear.
   On iPhone Safari there is still no prompt — use Share > Add to Home Screen,
   as the help sheet says.

NOTE: the stream, shows, City Life / Daily Post, Shout-out and Advertise
pages are unchanged in index.html — only the install wiring changed.
