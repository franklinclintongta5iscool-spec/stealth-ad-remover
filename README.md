# 🕵️‍♂️ Stealth Ad Remover

**Stealth Ad Remover** is a lightweight browser extension that quietly removes intrusive ads from websites, giving you a cleaner, faster, and distraction-free browsing experience. No popups, no banners, no video interruptions—just pure content.

---

## ✨ Features

- 🚫 Removes banner ads, popups, and video overlays
- ⚡ Loads quickly and runs silently in the background
- 🔒 No tracking, no data collection, 100% privacy-respecting
- 🧩 Easy to install and use—no configuration needed

---

## 🛠️ Installation

### 🔹 Chrome

1. Clone or download this repository to your computer.
2. Open Chrome and go to `chrome://extensions/`.
3. Enable **Developer mode** (toggle in the top right).
4. Click **Load unpacked**.
5. Select the folder containing the extension files (e.g., `stealth-ad-remover`).

### 🔹 Firefox

1. Clone or download this repository.
2. Open Firefox and go to `about:debugging`.
3. Click **This Firefox** → **Load Temporary Add-on**.
4. Select the `manifest.json` file inside your extension folder.

> ⚠️ Note: Firefox temporary add-ons will be removed when the browser restarts. For permanent installation, you’ll need to package and submit to Mozilla Add-ons.

---

## 📂 Folder Structure

```plaintext
stealth-ad-remover/
├── manifest.json       # Extension metadata and permissions
├── content.js          # Main script that removes ads
├── icons/              # Optional icons for the extension
└── README.md           # You're reading it!
