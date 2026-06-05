<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 280" width="900" height="280">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0a0a0f"/>
      <stop offset="50%" style="stop-color:#0d1117"/>
      <stop offset="100%" style="stop-color:#0a0a0f"/>
    </linearGradient>
    <linearGradient id="accent" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#00d4ff"/>
      <stop offset="50%" style="stop-color:#7c3aed"/>
      <stop offset="100%" style="stop-color:#00d4ff"/>
    </linearGradient>
    <linearGradient id="glow1" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#00d4ff;stop-opacity:0.3"/>
      <stop offset="100%" style="stop-color:#7c3aed;stop-opacity:0"/>
    </linearGradient>
    <linearGradient id="glow2" x1="100%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#7c3aed;stop-opacity:0.3"/>
      <stop offset="100%" style="stop-color:#00d4ff;stop-opacity:0"/>
    </linearGradient>
    <filter id="blur1">
      <feGaussianBlur stdDeviation="40"/>
    </filter>
    <filter id="blur2">
      <feGaussianBlur stdDeviation="2"/>
    </filter>
    <filter id="glow">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- Background -->
  <rect width="900" height="280" fill="url(#bg)" rx="16"/>

  <!-- Glow orbs -->
  <circle cx="150" cy="140" r="120" fill="url(#glow1)" filter="url(#blur1)"/>
  <circle cx="750" cy="140" r="120" fill="url(#glow2)" filter="url(#blur1)"/>

  <!-- Grid lines -->
  <g opacity="0.06" stroke="#00d4ff" stroke-width="0.5">
    <line x1="0" y1="56" x2="900" y2="56"/>
    <line x1="0" y1="112" x2="900" y2="112"/>
    <line x1="0" y1="168" x2="900" y2="168"/>
    <line x1="0" y1="224" x2="900" y2="224"/>
    <line x1="180" y1="0" x2="180" y2="280"/>
    <line x1="360" y1="0" x2="360" y2="280"/>
    <line x1="540" y1="0" x2="540" y2="280"/>
    <line x1="720" y1="0" x2="720" y2="280"/>
  </g>

  <!-- Border -->
  <rect width="899" height="279" fill="none" stroke="url(#accent)" stroke-width="1" rx="16" opacity="0.5"/>

  <!-- Top accent line -->
  <rect x="200" y="0" width="500" height="2" fill="url(#accent)" rx="1"/>

  <!-- Bot icon circle -->
  <circle cx="450" cy="72" r="32" fill="#0d1117" stroke="url(#accent)" stroke-width="1.5"/>
  <text x="450" y="80" font-size="28" text-anchor="middle" fill="url(#accent)" filter="url(#glow)">🤖</text>

  <!-- Main title -->
  <text x="450" y="138" font-family="'Courier New', monospace" font-size="42" font-weight="900" text-anchor="middle" fill="url(#accent)" filter="url(#glow)" letter-spacing="6">BULTERBOT</text>

  <!-- Subtitle -->
  <text x="450" y="163" font-family="'Courier New', monospace" font-size="13" text-anchor="middle" fill="#64748b" letter-spacing="4">WhatsApp Bot Multi-Device • by kyyinfinite</text>

  <!-- Divider -->
  <line x1="300" y1="178" x2="600" y2="178" stroke="url(#accent)" stroke-width="0.8" opacity="0.6"/>

  <!-- Feature badges -->
  <g font-family="'Courier New', monospace" font-size="11" fill="#94a3b8">
    <rect x="120" y="192" width="100" height="22" rx="11" fill="#00d4ff" fill-opacity="0.1" stroke="#00d4ff" stroke-width="0.8" stroke-opacity="0.5"/>
    <text x="170" y="207" text-anchor="middle" fill="#00d4ff">⚡ Baileys</text>

    <rect x="235" y="192" width="100" height="22" rx="11" fill="#7c3aed" fill-opacity="0.1" stroke="#7c3aed" stroke-width="0.8" stroke-opacity="0.5"/>
    <text x="285" y="207" text-anchor="middle" fill="#a78bfa">🧠 Groq AI</text>

    <rect x="350" y="192" width="100" height="22" rx="11" fill="#00d4ff" fill-opacity="0.1" stroke="#00d4ff" stroke-width="0.8" stroke-opacity="0.5"/>
    <text x="400" y="207" text-anchor="middle" fill="#00d4ff">📦 SQLite</text>

    <rect x="465" y="192" width="100" height="22" rx="11" fill="#7c3aed" fill-opacity="0.1" stroke="#7c3aed" stroke-width="0.8" stroke-opacity="0.5"/>
    <text x="515" y="207" text-anchor="middle" fill="#a78bfa">🎨 Canvas</text>

    <rect x="580" y="192" width="110" height="22" rx="11" fill="#00d4ff" fill-opacity="0.1" stroke="#00d4ff" stroke-width="0.8" stroke-opacity="0.5"/>
    <text x="635" y="207" text-anchor="middle" fill="#00d4ff">🔒 MIT License</text>
  </g>

  <!-- Status indicator -->
  <circle cx="430" cy="250" r="4" fill="#22c55e">
    <animate attributeName="opacity" values="1;0.3;1" dur="2s" repeatCount="indefinite"/>
  </circle>
  <text x="442" y="254" font-family="'Courier New', monospace" font-size="11" fill="#22c55e">ACTIVE</text>
  <text x="530" y="254" font-family="'Courier New', monospace" font-size="11" fill="#334155">v1.0.0 • Node.js</text>

  <!-- Corner decorations -->
  <path d="M 16 40 L 16 16 L 40 16" stroke="url(#accent)" stroke-width="2" fill="none" opacity="0.7"/>
  <path d="M 860 40 L 860 16 L 884 16" stroke="url(#accent)" stroke-width="2" fill="none" opacity="0.7"/>
  <path d="M 16 240 L 16 264 L 40 264" stroke="url(#accent)" stroke-width="2" fill="none" opacity="0.7"/>
  <path d="M 860 240 L 860 264 L 884 264" stroke="url(#accent)" stroke-width="2" fill="none" opacity="0.7"/>
</svg>

<br/>

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Baileys-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://github.com/whiskeysockets/baileys)
[![License](https://img.shields.io/badge/License-MIT-7c3aed?style=for-the-badge)](LICENSE)
[![Author](https://img.shields.io/badge/Author-kyyinfinite-00d4ff?style=for-the-badge&logo=github)](https://github.com/kyyinfinite)

</div>

---

## ✦ Tentang BulterBot

**BulterBot** adalah WhatsApp bot multi-device berbasis [Baileys](https://github.com/whiskeysockets/baileys) dengan integrasi AI (Groq), fitur grup lengkap, sistem premium, dan banyak plugin siap pakai. Script ini **100% GRATIS** dan open source untuk komunitas.

> ⚠️ Dilarang keras memperjualbelikan script ini. Hargai karya developer!

---

## ✦ Fitur Unggulan

<div align="center">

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

</div>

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
global.owner    = "628xxxxxxxxxx"   // Nomor owner (dengan kode negara)
global.nobot    = "628xxxxxxxxxx"   // Nomor bot
global.namaBot  = "BulterBot"       // Nama bot
global.namaowner = "namakamu"       // Nama owner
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

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 60" width="600" height="60">
  <defs>
    <linearGradient id="footerBg" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#0a0a0f"/>
      <stop offset="50%" style="stop-color:#0d1117"/>
      <stop offset="100%" style="stop-color:#0a0a0f"/>
    </linearGradient>
    <linearGradient id="footerLine" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#00d4ff;stop-opacity:0"/>
      <stop offset="30%" style="stop-color:#00d4ff"/>
      <stop offset="70%" style="stop-color:#7c3aed"/>
      <stop offset="100%" style="stop-color:#7c3aed;stop-opacity:0"/>
    </linearGradient>
  </defs>
  <rect width="600" height="60" fill="url(#footerBg)" rx="8"/>
  <rect x="0" y="0" width="600" height="1" fill="url(#footerLine)"/>
  <text x="300" y="26" font-family="'Courier New', monospace" font-size="12" text-anchor="middle" fill="#64748b">Made with ❤️ by</text>
  <text x="300" y="46" font-family="'Courier New', monospace" font-size="14" font-weight="bold" text-anchor="middle" fill="url(#footerLine)">kyyinfinite • © BulterBot 2026</text>
</svg>

**[GitHub](https://github.com/kyyinfinite/bulterBot)** • **[WhatsApp Channel](https://whatsapp.com/channel/0029VbBOXZ6AojZ23z5ieI3z)**

</div>
