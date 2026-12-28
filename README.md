# Myra AI Assistant — Install Guide

Ye folder ek complete, offline-ready **Progressive Web App (PWA)** package hai.

## Phone par kaise install karein? (2 minute, FREE)

1. Is folder (`myra-ai-assistant/`) ya zip ko kisi bhi free static host par upload karein:
   - **Netlify Drop:** https://app.netlify.com/drop par drag & drop karein — turant HTTPS link mil jayega.
   - **GitHub Pages** ya **Vercel** bhi use kar sakte hain.
2. Wo HTTPS link apne phone ke browser mein kholein:
   - **Android (Chrome):** App ke top bar mein **Install** button dabayein (ya Chrome menu `⋮` → **Install app / Add to Home screen**).
   - **iPhone (Safari):** Share icon (`⬆`) → **Add to Home Screen**.
3. Home screen par **Myra AI** icon aa jayega — full-screen app ki tarah chalega aur offline bhi open hoga!

## Files
- `index.html` — Complete Myra AI app (with PWA install prompt & offline Service Worker registration)
- `manifest.json` — App name, theme colors, standalone mode & icons
- `sw.js` — Offline cache Service Worker
- `vendor/tailwindcss.min.js` — Local Tailwind script (offline support)
- `icons/` — App icons (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png`)
