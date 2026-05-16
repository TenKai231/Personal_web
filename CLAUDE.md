# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 1. Ringkasan Project

- **Nama:** Rama Ferdiansyah - Data Engineering Portfolio (Nocturne Edition).
- **Tujuan:** Website portfolio pribadi untuk menampilkan profil profesional, kemampuan teknis, pendidikan, sertifikasi, pengalaman, proyek, dan kanal kontak.
- **Target pengguna:** Perekrut, calon pemberi kerja, dan pihak yang mencari kolaborasi internship, part-time, atau freelance di bidang data engineering, machine learning, cloud technology, dan information systems.
- **Status:** Aktif dikembangkan sebagai static site; konten sudah disinkronkan dengan content brief Obsidian. Status live/deploy aktif **BELUM DIKETAHUI**.
- **URL repository:** https://github.com/TenKai231/perosonal_web-
- **URL live:** **BELUM DIKETAHUI**.
- **Sumber konten tambahan:** `/home/tenkai/Obsidian Vault/3-Projects/WEB_PORTO/` berisi `Portfolio Website Content.md` (source of truth konten) dan `Redisain.md` (spesifikasi redesign Nocturne); cocokkan dengan HTML sebelum mengubah konten.

## 2. Tech Stack

- HTML5, CSS3, dan Vanilla JavaScript; tidak ada framework atau build tool lokal.
- Font Awesome 6.1.1 dimuat dari CDNJS di `index.html`.
- Form kontak mengirim POST langsung ke FormSubmit (`https://formsubmit.co/xman23one@gmail.com`).
- Tidak ada database atau backend di repository ini.
- Deployment dikonfigurasi melalui GitHub Actions pada `.github/workflows/jekyll-gh-pages.yml`, menggunakan GitHub Pages actions (`configure-pages`, `jekyll-build-pages`, artifact upload, dan deploy-pages). Status deployment aktual **BELUM DIKETAHUI**.
- Tidak ditemukan `package.json`, `requirements.txt`, Vite/Webpack config, test runner, linter, Cursor rules, atau Copilot instructions.

## 3. Struktur Folder

```text
.
├── index.html                         # Satu halaman portfolio; semua section dan konten utama
├── style.css                          # Seluruh layout, tema Nocturne, komponen, dan responsive media queries
├── script.js                          # Typing animation, menu mobile, sticky navbar, smooth scroll, scroll spy
├── document/
│   └── Rama_Ferdianyah_2026.pdf       # CV yang diunduh dari section Resident (nama file masih typo)
├── images/                            # Logo Nocturne, foto profil, logo institusi/perusahaan, project images
├── Video/
│   └── city-skyline.mp4               # Background video sinematik untuk landing Home
├── .github/workflows/
│   └── jekyll-gh-pages.yml            # Build/deploy GitHub Pages saat push ke main
├── .gitignore                         # Ignore OS, editor, build output, env, dan log
├── CLAUDE.md                          # Panduan kerja AI agent
└── README.md                          # Deskripsi, stack, fitur, section, dan instruksi dasar
```

Arsitekturnya adalah **single-page static site**: `index.html` mendefinisikan urutan section dan asset references; `style.css` mengatur tampilan; `script.js` menambahkan perilaku client-side setelah `DOMContentLoaded`. Tidak ada routing, komponen, state store, server, atau API internal.

## 4. Perintah Penting

Tidak ada dependency yang perlu di-install dan tidak ada script npm.

```bash
# Clone dan masuk project
git clone https://github.com/TenKai231/perosonal_web-.git
cd perosonal_web-

# Jalankan static server lokal (Python 3)
python3 -m http.server 8000
# buka http://localhost:8000

# Alternatif jika tersedia
npx serve .
```

- **Build:** tidak ada build step lokal; GitHub Actions membangun source menjadi `_site` saat deploy.
- **Lint:** tidak tersedia.
- **Test:** tidak tersedia. Untuk smoke test manual, jalankan server lokal dan cek anchor navigation, menu mobile, form, asset, video, dan download CV di browser.
- **Single test:** tidak berlaku karena belum ada test runner.
- **Deploy:** push ke branch `main` memicu `.github/workflows/jekyll-gh-pages.yml`; deployment aktual perlu diverifikasi di GitHub Actions/Pages.

## 5. Konvensi Kode dan Desain

- Markup memakai semantic sectioning (`nav`, `section`, `header`, `footer`) dengan anchor IDs untuk navigasi satu halaman.
- JavaScript memakai `const`/`let`, camelCase, optional chaining, dan satu `DOMContentLoaded` wrapper. Perilaku diinisialisasi dengan query selector terhadap class/ID yang ada di HTML (`.text2`, `.home`, `.nav-list`, `.menu-btn`, `a[href^="#"]`).
- CSS memakai kebanyakan kebab-case class names, komentar pemisah section, dan custom properties di `html` untuk palette. Pertahankan pola section-specific selectors dan media queries yang sudah ada.
- Tema visual **Nocturne**: Void `#070b14`, Midnight `#101b2a`, Surface `#142236`, Steel `#20364d`, Neon Cyan `#56c8e8`, Moonlight `#a7b8d0`, Heading `#edf4fa`, Body `#a6b5c7`, Muted `#71839a`. Glassmorphism hanya pada panel welcome; hindari efek neon berlebihan.
- Font utama yang dideklarasikan adalah `Roboto`; import Space Grotesk/Inter/JetBrains Mono dari spesifikasi redesign belum diterapkan.
- Layout desktop memakai flex/grid dengan padding section sekitar `8%`; breakpoint utama berada di `1200px`, `1080px`, `968px`, `768px`, dan `668px`.
- Hover cards/buttons, gradient, border radius, shadow, fixed navbar, dan mobile off-canvas menu merupakan bagian dari bahasa desain yang sudah dipakai.
- Asset path bersifat relatif dan case-sensitive. Pertahankan nama file yang ada saat mereferensikan gambar/PDF.

## 6. Konten dan Halaman Web

`index.html` hanya memiliki satu halaman dengan urutan section: Home (video + welcome glass panel), Resident/About (`#about`), Skills, Education, Certifications, CTA, Experience, Languages (`section.organizations id="languages"`), Projects, Contact, dan Footer. Navbar menautkan semuanya melalui fragment IDs (`#home`, `#about`, `#skills`, `#education`, `#certifications`, `#experience`, `#languages`, `#projects`, `#contact`).

Fitur yang sudah ada:

- Landing sinematik dengan video `Video/city-skyline.mp4`, overlay gelap, logo Nocturne, dan CTA `Enter District`.
- Typing animation untuk tiga role di section Resident.
- Responsive navbar fixed dengan background solid, menu mobile, close saat item dipilih atau klik di luar.
- Sticky navbar state `.home.active` dan active-link scroll spy berbasis `IntersectionObserver`.
- Smooth scrolling dengan offset navbar dan `scroll-margin-top: 96px` di section.
- Download CV dari section Resident.
- Link LinkedIn, GitHub, Medium, email, dan project eksternal.
- Kartu pendidikan (3, termasuk organisasi INTEL), 24 sertifikasi, 7 proyek, pengalaman, bahasa, dan highlight cards dengan hover states.
- Contact form POST ke FormSubmit.
- `prefers-reduced-motion` menyembunyikan `.hero-video` dan mengurangi animasi.

Konten sudah disinkronkan dengan `Portfolio Website Content.md`: 7 kategori skills, 24 sertifikasi, 7 proyek, pengalaman lengkap, bahasa, dan CTA.

## 7. Roadmap

- [ ] **Prioritas: tinggi** — Verifikasi URL live dan konfigurasi GitHub Pages; **catatan:** belum dapat disimpulkan dari file lokal.
- [ ] **Prioritas: sedang** — Lengkapi data proyek `Machine Learning Pipelines` (tanggal, link repo) dan siapkan `images/project_ml.png`; saat ini memakai placeholder icon dan `Date TBD`.
- [ ] **Prioritas: sedang** — Ganti link placeholder `#` pada proyek `Data Engineer` bila repo tersedia.
- [ ] **Prioritas: sedang** — Perbaiki typo nama file CV `Ferdianyah` bila file CV terbaru tersedia; **catatan:** update nama file dan reference di HTML secara konsisten, jangan menghapus file tanpa konfirmasi.
- [ ] **Prioritas: sedang** — Tambahkan Journal section dan upgrade typography (Space Grotesk/Inter/JetBrains Mono) sesuai `Redisain.md`.
- [ ] **Prioritas: rendah** — Tambahkan smoke-check atau test ringan untuk link/asset utama; **catatan:** saat ini tidak ada test/lint framework.
- [ ] **Prioritas: rendah** — Evaluasi aksesibilitas dan konsistensi bahasa section; **catatan:** pertahankan desain visual saat memperbaiki semantic HTML, focus state, dan label form.

## 8. Aturan Kerja untuk AI Agent

- Selalu baca `CLAUDE.md` dan content brief Obsidian di awal sesi yang menyentuh project ini.
- Jelaskan rencana singkat sebelum mengubah banyak file.
- Jangan hapus atau menimpa file tanpa konfirmasi.
- Jangan menambah dependency baru tanpa izin.
- Jangan commit atau push ke git kecuali diminta.
- Setelah mengubah kode, jalankan smoke check/build/lint/test yang tersedia; laporkan jika command memang tidak tersedia.
- Utamakan perubahan kecil yang mengikuti pola existing; asset dan konten perlu dicek silang dengan `index.html`.
- Berikan hasil berupa isi file lengkap yang siap ditempel bila diminta; jawaban default dalam Bahasa Indonesia dengan istilah teknis English seperlunya.

## 9. Hal yang Perlu Dihindari

- Jangan menganggap workflow Jekyll berarti project memakai Jekyll secara lokal; tidak ada konfigurasi Jekyll atau dependency lokal.
- Jangan menambahkan framework, bundler, atau dependency hanya untuk perubahan static HTML/CSS/JS sederhana.
- Jangan mengubah URL eksternal, data profil, tanggal pengalaman, atau isi sertifikasi berdasarkan asumsi.
- Jangan memakai `#` sebagai project URL baru tanpa menandainya sebagai placeholder.
- Jangan memindahkan/rename asset tanpa memperbarui semua reference; Linux hosting bersifat case-sensitive.
- Jangan merombak palette, breakpoint, atau struktur section tanpa mempertimbangkan responsive layout dan anchor navigation.

## 10. Catatan dan Pertanyaan Terbuka

- URL live/deploy GitHub Pages: **BELUM DIKETAHUI**.
- Tanggal dan link repo untuk proyek `Machine Learning Pipelines`: **BELUM DIKETAHUI**.
- Link repo untuk proyek `Data Engineer`: **BELUM DIKETAHUI**.
- Apakah CV akan diganti dengan file terbaru `Rama_Ferdiansyah_2026.pdf` (memperbaiki typo `Ferdianyah`)?
- Apakah Journal section dan font Space Grotesk/Inter/JetBrains Mono akan diimplementasikan pada tahap berikutnya?
