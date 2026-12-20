Character — Ready-to-Install PWA Bundle
================================================

How to turn this into an installed app on Android (free, ~2 minutes):

1. Unzip this folder.
2. Upload all 4 files (index.html, manifest.json, sw.js, icon.svg) to any free HTTPS static host:
   - Cloudflare Pages (pages.cloudflare.com -> Direct Upload)
   - Netlify Drop (app.netlify.com/drop)
   - GitHub Pages (create a repo, upload files, enable Pages in Settings)
3. Open your new https:// URL in Chrome on Android, tap the 3-dot menu -> "Add to Home screen" / "Install app".

Your characters, chats, personas, lorebooks, and settings are stored locally on your device in IndexedDB (with automatic migration from localStorage). Use Settings -> Full Backup anytime to export a JSON copy.
