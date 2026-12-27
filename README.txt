LEGEND CITY - launch package
Files: index.html (the game), manifest.webmanifest + icons (install-to-home-screen), sw.js (offline cache after first visit).
Host the whole folder over HTTPS (needed for install + offline):
 - Netlify Drop: drag this folder onto app.netlify.com/drop
 - GitHub Pages / Cloudflare Pages: upload the files to a repo and enable Pages
 - itch.io: zip these files, upload as "HTML" project, tick "played in the browser", fullscreen on
Local test: python3 -m http.server 8000, open http://localhost:8000
