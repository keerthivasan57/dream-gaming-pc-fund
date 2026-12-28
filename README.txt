DREAM GAMING PC FUND — ANDROID INSTALLABLE WEB APP

Files:
- index.html: savings tracker
- manifest.webmanifest: app name and install settings
- sw.js: offline caching
- icon-192.png and icon-512.png: app icons

IMPORTANT:
This is a Progressive Web App (PWA), not an APK. Android Chrome can install it
to the home screen after it is hosted on an HTTPS website.

Simple route:
1. Upload all files in this folder to a static HTTPS host (for example, a GitHub
   Pages site or another static web host).
2. Open the hosted index.html URL in Chrome on Android.
3. Open Chrome's menu (three dots) and choose "Install app" or "Add to Home screen".
4. Launch "PC Fund" from your home screen. It works offline after the first load.

Savings are stored locally in that browser/device. Clearing browser storage can
erase them, so keep a separate record of your balance.
