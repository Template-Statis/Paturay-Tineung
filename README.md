# 🎓 Portal Undangan Digital — Paturay Tineung & Pentas Seni TA 2026/2027
### Yayasan Pendidikan Ibadurrahman (MIS • MTsS • MAS)

Portal undangan digital interaktif dan responsif untuk acara **Paturay Tineung (Pelepasan Siswa) & Pentas Seni Tahun Ajaran 2026/2027** bagi seluruh jenjang pendidikan di bawah naungan **Yayasan Pendidikan Ibadurrahman**, Cihateup, Rajapolah, Tasikmalaya.

> *"Sebentuk tanda bakti, rasa syukur, dan takzim untuk seluruh Bapak/Ibu Guru tercinta."*

---

## ✨ Fitur Utama & Keunggulan Teknis

- **Arsitektur Multi-Jenjang Modular:** Portal utama terhubung ke 3 halaman undangan khusus sesuai karakter tiap jenjang (`MIS`, `MTsS`, dan `MAS`).
- **Sistem 5 Tema Warna Dinamis + Tombol Geser (*Draggable Snap-to-Edge*):**
  - Pengunjung dapat mengganti nuansa warna secara *real-time* antara **Royal Navy**, **Emerald Sage**, **Royal Burgundy**, **Midnight Plum**, dan **Obsidian Gold**.
  - Tombol palet melayang dapat digeser bebas, otomatis menempel ke tepi layar terdekat (*snap-to-edge*), meredup saat diam agar tidak mengganggu bacaan, serta menyinkronkan pilihan tema & posisinya antarhalaman menggunakan `localStorage` dan skrip *anti-flicker*.
- **Interaktivitas Visual & Efek Khusus (*Custom Canvas & Micro-interactions*):**
  - **Gerbang Sampul Animasi:** *Vertical Slide Gate* (MIS & MTsS) dan *Split Silk Curtain* (MAS) lengkap dengan ledakan *Dual-Cannon Confetti*.
  - **Latar Belakang Partikel Interaktif:** *Mouse-Repel Gold Dust* (Portal), *Twinkle Starfield* (MIS), *Firefly Bokeh* (MTsS), dan *Gold Embers + Shooting Star* (MAS).
  - **Web Audio Chime & Equalizer Musik:** Umpan balik suara kristal halus (*Web Audio API*) tanpa file eksternal dan indikator equalizer 3 batang pada pemutar musik latar.
  - **Lightbox Galeri Foto & Interactive Quote Slider:** Galeri geser horizontal yang dapat diperbesar layar penuh serta kartu untaian doa/ikrar siswa.
- **Utilitas Acara Lengkap:** Hitung mundur (*countdown timer*) presisi WIB, pengunduh jadwal otomatis ke kalender perangkat (`.ics`), integrasi peta lokasi Google Maps, dan tombol bagikan cepat ke WhatsApp.

---

## 📁 Struktur Direktori Proyek

```text
paturay-tineung-ibadurrahman-2027/
├── index.html                  # Portal Utama (Hub Pemilihan 3 Jenjang)
├── README.md                   # Dokumentasi Resmi Proyek
├── mis/
│   └── mis-index.html          # Undangan Khusus Tingkat Dasar (MIS)
├── mtss/
│   └── mtss-index.html         # Undangan Khusus Tingkat Menengah (MTsS)
├── mas/
│   └── mas-index.html          # Undangan Khusus Tingkat Aliyah (MAS)
└── assets/
    ├── audio/
    │   ├── backsound-ibadurrahman.mp3
    │   ├── musik-mis.mp3
    │   ├── musik-mtss.mp3
    │   └── musik-mas.mp3
    └── (mis-1..4.jpg, mtss-1..4.jpg, mas-1..4.jpg)
```

---

## 🛠️ Teknologi yang Digunakan

- **HTML5 Semantic & SEO Meta Tags**
- **Tailwind CSS (via CDN)** dengan konfigurasi *CSS Custom Properties* (`var(--...)`)
- **Vanilla JavaScript (ES6+)** (*IntersectionObserver*, *HTML5 Canvas 2D*, *Web Audio API*, *LocalStorage*)
- **Lucide Icons** & **Canvas Confetti**
- **Google Fonts:** *Cormorant Garamond*, *Plus Jakarta Sans*, dan *Amiri* (Kaligrafi Arab)

---

## 📅 Informasi Pelaksanaan Acara

- **Hari / Tanggal:** Sabtu, 19 Juni 2027
- **Waktu:** Pukul 08.00 WIB – Selesai
- **Tempat:** Lapangan Yayasan Pendidikan Ibadurrahman, Kp. Cihateup RT.004/RW.003, Desa Sukanagalih, Kec. Rajapolah, Kab. Tasikmalaya

---

## 👤 Persembahan

Dirancang dan dikembangkan dengan penuh takzim oleh:  
**Tamam Ainun Naim** — *Alumni MTs Ibadurrahman Lulusan 2024*
