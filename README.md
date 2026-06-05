<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,50:7c3aed,100:00d4ff&height=200&section=header&text=BulterBot&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=WhatsApp%20Bot%20Multi-Device%20%E2%80%A2%20by%20kyyinfinite&descAlignY=58&descSize=16&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&pause=1000&color=00D4FF&center=true&vCenter=true&width=600&lines=🤖+WhatsApp+Bot+Multi-Device;🧠+Powered+by+Groq+AI;⚡+Built+with+Baileys;💎+Free+%26+Open+Source" alt="Typing SVG"/>

<br/>

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Baileys-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://github.com/whiskeysockets/baileys)
[![AI](https://img.shields.io/badge/Groq-AI-FF6B35?style=for-the-badge&logo=openai&logoColor=white)](https://console.groq.com)
[![License](https://img.shields.io/badge/License-MIT-7c3aed?style=for-the-badge)](LICENSE)
[![Author](https://img.shields.io/badge/Author-kyyinfinite-00d4ff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kyyinfinite)
[![Status](https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge&logo=statuspage&logoColor=white)]()

</div>

---

## ✦ Tentang BulterBot

**BulterBot** adalah WhatsApp bot multi-device berbasis [Baileys](https://github.com/whiskeysockets/baileys) dengan integrasi AI (Groq), fitur grup lengkap, sistem premium, dan banyak plugin siap pakai. Script ini **100% GRATIS** dan open source untuk komunitas.

> ⚠️ Dilarang keras memperjualbelikan script ini. Hargai karya developer!

---

## ✦ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nodejs,js,sqlite,git,github,vscode&theme=dark" />

</div>

---

## ✦ Fitur Unggulan

| Kategori | Fitur |
|----------|-------|
| 🧠 **AI & Chat** | Groq AI multi-persona, conversation memory, mood cycling |
| 📥 **Downloader** | Instagram, Twitter/X, TikTok, YouTube, MediaFire |
| 🔍 **Stalk** | GitHub, NPM, ML (Mobile Legends), FF (Free Fire) |
| 🖼️ **Media** | Canvas image, sticker maker, HD image/video |
| 👥 **Grup** | Auto-welcome, goodbye card, anti-spam, flood protection |
| 🛡️ **Keamanan** | Anti-link, firewall, quarantine, escalation system |
| 💎 **Premium** | Sistem premium & sewa, invoice otomatis, payment gateway |
| 🔄 **Sistem** | Auto-backup, cron job, circadian rhythm, self-repair |
| 🌐 **Scraper** | Anime, lirik lagu, berita, dan banyak lagi |

---

## ✦ Persyaratan

- **Node.js** v18 atau lebih baru
- **npm** v8+
- Nomor WhatsApp aktif (khusus bot)
- API Key: [Groq](https://console.groq.com) *(opsional, untuk fitur AI)*

---

## ✦ Instalasi

```bash
# 1. Clone repository
git clone https://github.com/kyyinfinite/bulterBot.git
cd bulterBot

# 2. Install dependencies
npm install

# 3. Konfigurasi settings
nano settings.js
```

### Konfigurasi Wajib di `settings.js`

```js
global.owner     = "628xxxxxxxxxx"   // Nomor owner (dengan kode negara)
global.nobot     = "628xxxxxxxxxx"   // Nomor bot
global.namaBot   = "BulterBot"       // Nama bot
global.namaowner = "namakamu"        // Nama owner
```

### Tambahkan Groq API Key di `bulter.js`

```js
var GROQ_KEYS = [
  "gsk_xxxxxxxxxxxxxxxxxxxx",  // Groq API key kamu
]
```

> 💡 Dapatkan Groq API key gratis di [console.groq.com](https://console.groq.com)

---

## ✦ Menjalankan Bot

```bash
# Mode normal
node index.js

# Atau dengan npm
npm start
```

Scan QR code yang muncul di terminal menggunakan WhatsApp → **Perangkat Tertaut** → **Tautkan Perangkat**.

---

## ✦ Struktur Folder

```
BulterBot/
├── 📄 index.js          # Entry point utama
├── ⚙️  settings.js       # Konfigurasi bot
├── 🤖 bulter.js         # Core handler & AI
├── 📁 lib/
│   ├── scrape/          # Modul scraper
│   ├── canvas/          # Generator gambar
│   ├── main/            # Store & payment
│   └── system/          # Sistem utilities
├── 🔌 plugins/          # Plugin tambahan
├── 🗃️  database/         # Data bot (JSON & SQLite)
└── 🖼️  assets/           # Gambar & font
```

---

## ✦ Perintah Dasar

| Perintah | Fungsi |
|----------|--------|
| `.menu` | Tampilkan semua menu |
| `.ai [teks]` | Chat dengan Groq AI |
| `.sticker` | Buat stiker dari gambar |
| `.yt [url]` | Download YouTube |
| `.ig [url]` | Download Instagram |
| `.owner` | Info owner bot |
| `.ping` | Cek status bot |

---

## ✦ Lisensi & Ketentuan

```
MIT License — Free Script

✅ Boleh digunakan secara gratis
✅ Boleh dimodifikasi (dengan kredit)
✅ Boleh dibagikan ulang (dengan link repo asli)

❌ DILARANG diperjualbelikan
❌ DILARANG menghapus kredit developer
```

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,50:7c3aed,100:00d4ff&height=120&section=footer&text=Made%20with%20%E2%9D%A4%EF%B8%8F%20by%20kyyinfinite&fontSize=20&fontColor=ffffff&fontAlignY=65&animation=fadeIn" width="100%"/>

</div>
