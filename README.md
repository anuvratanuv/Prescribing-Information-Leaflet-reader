# 💊 PI Explorer — Prescribing Information Explorer

A lightweight, **single-page web app** that turns a Prescribing Information (PI) document into an interactive, color-coded explorer with **text-to-speech** support.

Upload a PI document → tap colorful section boxes → tap sub-section boxes → read or **listen** to the full content.

**No backend. No build step. Runs entirely in the browser.**

---

## ✨ Features

- 📄 **Upload or paste** a Prescribing Information document (`.txt`, `.md`, `.csv`)
- 🎨 **Colorful section boxes** — each top-level heading gets its own gradient color with a **serial number**
- 🔽 **Drill-down navigation** — tap a heading → see sub-headings (in the *same* parent color) → tap a sub-heading → see the full content
- 🔊 **Audio playback** — press **Listen** to hear the content read aloud using the browser's Web Speech API; press **Stop** to cancel
- ↩️ **Back navigation** — breadcrumb-style stack navigation
- ⚡ **Auto-parsing** — automatically detects numbered headings (e.g. `1 INDICATIONS`, `2.1 Dosage`) and ALL-CAPS headings
- 📱 **Responsive** — works on desktop, tablet, and mobile
- 🌐 **GitHub Pages ready** — just one file (`index.html`)

---

## 🖼️ How It Works (User Flow)
