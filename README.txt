ምሴተ ዝማሬ — Installable web app (PWA)

FILES
  index.html            the app (your original page + install support)
  manifest.webmanifest  app name, colors, icons
  sw.js                 service worker (offline support)
  icons/                app icons (192, 512, maskable, Apple touch, favicon)

HOW TO PUBLISH (GitHub Pages, same as your current site)
  1. Upload ALL files and the icons/ folder to the repository root
     (pawlosm40-dev/msyetezmare), replacing index.html.
  2. Open https://pawlosm40-dev.github.io/msyetezmare/ once while online.
  3. Install:
       Android / Chrome / Edge : tap the "ጫን" banner, or menu > Install app
       iPhone / iPad (Safari)  : Share > Add to Home Screen
       Desktop Chrome / Edge   : install icon in the address bar

NOTES
  * Must be served over HTTPS (GitHub Pages is). Opening index.html directly
    from a folder (file://) works as a normal page but cannot be installed.
  * After the first online visit the app works fully offline. The Google Fonts
    are cached the first time they load.
  * When you edit any file, change VERSION in sw.js (e.g. 'v2') so installed
    apps pick up the update.
