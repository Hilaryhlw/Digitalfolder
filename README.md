# 📁 Digital Folder

> **An encrypted, offline-first PWA for storing travel documents — boarding passes, insurance policies, visas, photos and more.**

![PWA](https://img.shields.io/badge/PWA-ready-0c2d5e?logo=pwa)
![Encryption](https://img.shields.io/badge/encryption-AES--256--GCM-c9a84c)
![Offline](https://img.shields.io/badge/offline-first-1a7a4a)
![Single file](https://img.shields.io/badge/deploy-single%20file-informational)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## ✨ Features

| Feature | Detail |
|---|---|
| 🔒 **AES-256-GCM encryption** | Every file encrypted before it touches storage |
| 🔑 **PIN lock** | 6-digit PIN · PBKDF2 310,000 iterations · auto-lock after 5 min |
| 📄 **PDF support** | Store & open PDFs fully offline via Blob URLs |
| 🖼️ **Photos & images** | Passport scans, insurance cards, boarding pass photos |
| 📵 **100% offline** | IndexedDB + Service Worker — works on a plane |
| 🏠 **Add to Home Screen** | Native app icon on iOS & Android |
| 🗂️ **Categories** | Boarding · Insurance · Visa · Photos · Other |
| 🗑️ **Zero server** | Nothing ever leaves your device |

---

## 🚀 Deploy to GitHub Pages (2 minutes)

### Option A — Upload via GitHub UI
1. Create a new repository on GitHub
2. Click **Add file → Upload files**
3. Upload `index.html`
4. Go to **Settings → Pages → Source: Deploy from branch → main → / (root)**
5. Your app is live at `https://YOUR_USERNAME.github.io/REPO_NAME/`

### Option B — Git CLI
```bash
git init
git add index.html README.md .gitignore
git commit -m "Initial commit — Digital Folder PWA"
git remote add origin https://github.com/YOUR_USERNAME/digital-folder.git
git push -u origin main
# Then enable GitHub Pages in repo Settings → Pages
```

---

## 📱 Add to Home Screen

### iOS (Safari)
1. Open your GitHub Pages URL in **Safari**
2. Tap **Share** → **Add to Home Screen**
3. The Digital Folder icon appears on your home screen

### Android (Chrome)
1. Open your GitHub Pages URL in **Chrome**
2. Tap the **Install** banner at the bottom, or tap **⋮ Menu → Add to Home screen**

> **Note:** The app must be served over HTTPS for the Service Worker and PWA install to work. GitHub Pages provides HTTPS automatically.

---

## 🔐 Security Model

```
Your PIN
   │
   ▼
PBKDF2 (SHA-256, 310,000 iterations, random salt)
   │
   ▼
AES-256 CryptoKey  ◄── never stored, lives only in memory
   │
   ▼
AES-256-GCM encrypt (random 12-byte IV per file)
   │
   ▼
Ciphertext  ──► IndexedDB (on your device only)
```

- **PIN is never stored** — only a PBKDF2-derived key is held in memory
- **Wrong PIN = unreadable data** — no backdoor, no recovery without PIN
- **Auto-locks** after 5 minutes of inactivity
- **Wipe option** in Settings deletes all data and resets the PIN

---

## 🗂️ Repository Structure

```
digital-folder/
├── index.html      # Complete PWA — single self-contained file
├── README.md       # This file
└── .gitignore
```

The entire app — HTML, CSS, JavaScript, Web Crypto, Service Worker, and all icons — is bundled into `index.html`. No build step, no dependencies, no node_modules.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Encryption | Web Crypto API — AES-256-GCM + PBKDF2 |
| Storage | IndexedDB |
| Offline | Service Worker (Cache API, registered via Blob URL) |
| PWA manifest | Injected at runtime via JS Blob (enables icons without extra files) |
| Icons | Embedded as base64 — zero external files |
| Fonts | DM Sans (Google Fonts CDN) |
| Icons UI | Tabler Icons (jsDelivr CDN) |
| Framework | Vanilla JS — no build tools required |

---

## 🔧 Local Development

No build step needed — just serve the file over HTTP/HTTPS:

```bash
# Python
python3 -m http.server 8080

# Node (npx)
npx serve .

# Then open http://localhost:8080
```

> Service Workers require `localhost` or HTTPS. Opening `index.html` directly as a `file://` URL will work for the UI but won't register the Service Worker.

---

## 📄 License

MIT — free to use, modify, and redistribute.
