# FileVault — All-in-One File Reader PWA

A beautiful, privacy-first file reader that runs **100% on your device**.  
No uploads. No accounts. No data collected. Ever.

## Features
- 📄 **PDF** — continuous scroll, lazy page loading, zoom
- 🖼️ **Images** — JPG, PNG, GIF, WebP, SVG, BMP
- 🌐 **HTML** — sandboxed iframe preview
- 📝 **Markdown** — rendered with full syntax support
- 📊 **CSV** — sortable table view
- ⚙️ **JSON** — syntax highlighted
- 🎬 **Video** — MP4, WebM, MOV
- 🎵 **Audio** — MP3, WAV, OGG, FLAC
- 💻 **Code** — 30+ languages with word wrap toggle
- 🌙 **Dark/Light mode** with system preference detection
- 📱 **Mobile-first** with bottom navigation
- 💾 **PWA** — installable on mobile & desktop, works offline

## Deploy to Vercel

```bash
# 1. Clone or download this folder
# 2. Install Vercel CLI
npm i -g vercel

# 3. Deploy
cd filevault
vercel

# 4. Follow the prompts → your app is live!
```

Or drag-and-drop this folder to [vercel.com/new](https://vercel.com/new).

## File Structure
```
filevault/
├── index.html      ← Main app (single file, fully self-contained)
├── manifest.json   ← PWA manifest
├── sw.js           ← Service worker (offline support)
├── vercel.json     ← Vercel routing config
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## Run locally on your mobile

You can serve the contents locally and access them from your phone on the same Wi‑Fi network.

- Start the Node static server (binds to all interfaces so mobile can reach it):

```bash
# from the repository root
cd filevault
PORT=8080 npm start
```

- Then find your machine IP (example):

```bash
ip addr show    # look for your wifi/ethernet IP, e.g. 192.168.1.42
```

- Open on your phone's browser:

http://<YOUR_MACHINE_IP>:8080

- Quick alternative using Python (no Node required):

```bash
cd filevault
python3 -m http.server 8080 --bind 0.0.0.0
```

Notes:
- If you use Chrome on Android and the site is not served over HTTPS, you may need to enable "Add to Home screen" prompts differently; for PWA testing use the browser's install UI.
- If your phone can't access the server, check firewall rules or ensure both devices are on the same network.

## Privacy
All file reading happens in your browser using the [File API](https://developer.mozilla.org/en-US/docs/Web/API/File_API).  
**Zero bytes** of your files ever leave your device.
