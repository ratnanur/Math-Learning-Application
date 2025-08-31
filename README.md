# Aplikasi Matematika SMKN 10 Jeneponto

Aplikasi web pembelajaran matematika (static site) yang siap dipublish di GitHub Pages.

## Struktur Folder
```
smkn10-matematika-app/
├── index.html
├── assets/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   └── app.js
│   └── img/
├── .github/
│   └── workflows/
│       └── pages.yml
├── .gitignore
├── LICENSE
└── README.md
```

## Menjalankan Secara Lokal
- Pilihan 1 (paling mudah): buka **index.html** langsung di browser.
- Pilihan 2 (direkomendasikan): gunakan ekstensi **Live Server** (VS Code) agar routing & asset bekerja optimal.

## Deploy ke GitHub Pages
1. Buat repository baru bernama `smkn10-matematika-app` (atau nama lain).
2. Push semua isi folder ini ke branch `main`.
3. Workflow **GitHub Actions** akan otomatis membangun & mem-publish ke Pages.
4. Buka **Settings → Pages** dan pastikan **Source** diset ke **GitHub Actions**.
5. URL GitHub Pages akan tersedia di tab **Environments** atau di pengaturan Pages.

> Catatan: Tailwind menggunakan CDN dalam `index.html`, sehingga project ini **tidak butuh build step**. Jika kelak ingin build mandiri (PostCSS), Anda bisa menambahkan toolchain sendiri.

## Kredit
- Dibuat oleh: Ratna Nuranriani Syam, S.Pd.,Gr.
