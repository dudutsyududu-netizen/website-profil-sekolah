# Architecture — Website Profil Sekolah

## 1. Gambaran Umum
Website profil sekolah menggunakan arsitektur web statis/dinamis ringan agar cepat dimuat dan mudah dikelola.

## 2. Rencana Teknologi (Tech Stack)
- **Frontend:** HTML5, CSS3, JavaScript (atau framework sesuai kebutuhan seperti Tailwind CSS / Bootstrap).
- **Backend / Database (opsional untuk tahap lanjut):** PHP / Laravel + SQLite atau MySQL untuk mengelola berita dan data dinamis.
- **Hosting / Deployment:** GitHub Pages (untuk versi statis) atau web hosting standar.

## 3. Struktur Folder Proyek
```text
website-profil-sekolah/
├── AGENTS.md          # Petunjuk utama proyek
├── README.md          # Ringkasan repositori
├── docs/              # Dokumentasi perencanaan
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── PLAN.md
│   └── PROGRESS.md
└── src/               # (Tahap berikutnya) Kode sumber website
