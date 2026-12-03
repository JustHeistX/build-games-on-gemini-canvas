# Build Games on Gemini Canvas (v3)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Bilingual Documentation:** [Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

A structured A-to-Z AI skill for designing and building interactive educational games for **school classrooms (PAUD, TK, SD, up to SMP/SMA)** inside **Gemini Canvas** and ready to embed on **Google Sites** - featuring fast material/photo-to-game input, modern visual styles, built-in SFX & BGM, a Teacher Panel, WhatsApp score reporting, and printable Mini Certificates. No coding experience required.

## Example Games / Contoh Game yang Bisa Dibuat

| PAUD / TK (Ages 3-6) - Tangkap Balon Warna | SD Kelas 1-3 (Grades 1-3) - Petualangan Hitung |
| :---: | :---: |
| ![PAUD/TK Tangkap Balon Warna](assets/preview-tk-balon-warna.jpg) | ![SD Kelas 1-3 Petualangan Hitung Luar Angkasa](assets/preview-sd-petualangan-hitung.jpg) |

**SD Kelas 4-6 & SMP/SMA - Adu Cepat 2 Tim Proyektor Kelas (Classroom Tug-of-War)**

![SD Kelas 4-6 Adu Cepat 2 Tim Rantai Makanan](assets/preview-sd-adu-cepat-tim.jpg)

---

## Bahasa Indonesia

### Tentang Skill Ini (Versi 3)

**Build Games on Gemini Canvas v3** membantu guru, orang tua, dan pemula non-coding merancang serta membuat game edukasi interaktif untuk **PAUD, TK, SD, hingga SMP/SMA** di Gemini Canvas yang tidak hanya seru dimainkan di proyektor kelas, tetapi juga **aman dan rapi saat ditempel ke portal Google Sites** untuk latihan siswa di rumah.

### Apa yang Baru di v3?

- **100% Siap Tempel ke Google Sites:** Kode game dilindungi dari batasan *sandbox iframe* Google Sites (penyimpanan `localStorage` aman dengan cadangan memori, tombol Fullscreen punya mode fokus cadangan, tinggi layar fleksibel anti terpotong), ditambah panduan 3 langkah pasang ke Google Sites di akhir sesi.
- **Kirim Skor ke WhatsApp Guru (Tanpa Server):** Siswa cukup ketik nama lalu klik tombol kirim di layar akhir—otomatis membuka pesan WhatsApp siap kirim berisi nama, skor, dan daftar soal yang masih salah (plus tombol salin teks untuk pengguna laptop).
- **Sertifikat Mini Siap Simpan/Cetak:** Layar akhir bisa menampilkan kartu sertifikat bergaya menarik berisi nama siswa, judul game, bintang/skor, dan tanggal otomatis yang bersih saat di-screenshot atau di-print/Save PDF.
- **Jalur Cepat dari Materi / Foto Buku / RPP:** Guru bisa langsung menempelkan teks ringkasan bab, RPP, daftar kosakata, atau mengunggah foto halaman buku paket di Tahap 1 agar AI otomatis mengekstrak bank soalnya.
- **11 Mekanik Game & 7 Gaya Visual Modern:** Ditambah 2 mekanik interaktif baru (**Papan Tulis / Tracing Huruf & Angka** untuk PAUD/TK dan **Simulasi Interaktif** untuk SD-SMA), 2 gaya visual modern (**Pixel Arcade Retro** dan **Modern Clean / Bento UI**), serta **musik latar (BGM) chiptune ringan** bawaan browser yang bisa dimatikan terpisah dari efek suara.
- **Format Matematika Rapi:** Pecahan bertumpuk, pangkat, dan simbol operasi matematika ditampilkan bersih seperti buku pelajaran.

### Alur Kerja A sampai Z (5 Tahap)

1. **Tahap 1: Gali Ide & Target (atau Jalur Cepat Materi)**
   Guru bisa langsung kirim ringkasan materi/foto buku paket, atau menjawab 5 pertanyaan singkat: jenjang usia, mata pelajaran/topik, tempat tayang (proyektor, HP, atau Google Sites), pilihan fitur tambahan (Panel Edit Soal, Kirim Skor WA, Sertifikat Mini), dan tema visual.
2. **Tahap 2: Pilih Konsep Game & Arah Visual (Concepting)**
   AI menawarkan **3 pilihan konsep game** dari 11 mekanik teruji (Tangkap Jawaban, Sortir Keranjang, Petualangan Peta, Cocokkan Pasangan, Tarik Tambang 2 Tim, Susun Urutan, Papan Jeopardy, Escape Room, Cerita Bercabang, Papan Tracing PAUD/TK, dan Simulasi Interaktif) lengkap dengan 7 preset visual.
3. **Tahap 3: Blueprint Mini & Bank Soal (Wajib ACC)**
   AI menyusun alur layar, arah visual & audio, aturan skor ramah usia, **daftar soal lengkap beserta kunci jawaban**, serta fitur kelas. Kode baru dibuat setelah kamu menyetujuinya.
4. **Tahap 4: Bangun Game di Gemini Canvas**
   AI menghasilkan **satu file HTML mandiri** tanpa link gambar atau audio eksternal, lengkap dengan tombol 3D empuk atau Bento modern, SFX + BGM terpisah, pembaca soal bahasa Indonesia (PAUD/TK), Panel Guru, Kirim Skor WA, Sertifikat Mini, dan perlindungan khusus Google Sites.
5. **Tahap 5: Uji Coba, Pasang ke Google Sites, & Revisi Aman**
   AI memberi checklist tes cepat, panduan 3 langkah menempelkan game ke Google Sites (*Full Page Embed*), dan tips revisi **satu perubahan per pesan**.

### Cara Pasang (Install) ke Gemini

#### Cara 1: Upload Folder Skill dari ZIP (Paling Mudah)

1. Download `build-games-on-gemini-canvas.zip` dari halaman **Releases** atau klik **Code -> Download ZIP** di repository ini, lalu ekstrak file ZIP-nya.
2. Buka **Gemini**, lalu masuk ke menu **Skills** (Skills Manager).
3. Klik **Upload / Import Skill**, lalu pilih folder `build-games-on-gemini-canvas`.
4. Pastikan status skill dalam keadaan **Aktif (Enabled)**.

#### Cara 2: Clone lewat Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Setelah di-clone, upload folder `build-games-on-gemini-canvas` ke menu **Skills** di Gemini.

### Cara Menempelkan Game ke Google Sites

1. Setelah game jadi di **Gemini Canvas**, salin seluruh kode HTML-nya.
2. Buka **Google Sites**, klik menu **Halaman (Pages) -> Tanda `+` -> Sematkan halaman penuh (Full page embed)** agar game tampil satu layar penuh.
3. Pilih tab **Sematkan kode (Embed code)**, tempel kode HTML game, klik **Berikutnya -> Sisipkan**, lalu klik **Publikasikan**.

### Contoh Prompt Siap Pakai

Buka chat baru di **Gemini**, aktifkan fitur **Canvas**, lalu coba salah satu prompt ini:

- *"Aku mau bikin game tracing menebalkan huruf A sampai E untuk anak PAUD yang ada suara bacaannya dan bisa ditempel ke Google Sites."*
- *"Bantu aku bikin game simulasi membaca jam dinding untuk anak kelas 2 SD, pakai sertifikat mini di akhir game."*
- *"Ini ringkasan materi pecahan kelas 4 SD [tempel materi]. Tolong buatkan game gaya Pixel Arcade Retro yang ada tombol Kirim Skor ke WhatsApp guru."*
- *"Bikin game Escape Room studi kasus IPS untuk kelas 8 SMP gaya Modern Clean untuk dimainkan di proyektor kelas."*

---

## English

### About This Skill (Version 3)

**Build Games on Gemini Canvas v3** guides teachers, parents, and non-technical beginners through a structured A-to-Z workflow to plan and build interactive educational games for **preschool, kindergarten, elementary, and secondary school classrooms (PAUD, TK, SD, SMP/SMA)** in **Gemini Canvas**—fully ready to embed on **Google Sites** for student practice at home.

### What's New in v3?

- **Google Sites Embed Ready:** Hardened against Google Sites sandboxed iframe limits (`try/catch` `localStorage` with memory fallback, safe Fullscreen fallback, and flexible viewport height), plus a built-in 3-step Google Sites publishing guide in Stage 5.
- **Zero-Backend WhatsApp Score Sharing:** Optional end-screen button that lets students send their name, score, and missed questions straight to their teacher via WhatsApp (plus a copy-to-clipboard fallback).
- **Printable Mini Certificates:** End-of-game award card featuring the student's name, game title, stars/score, automatic date, and clean print/PDF export.
- **Fast Material / Textbook Photo Input:** Teachers can paste lesson notes, vocabulary lists, or upload a textbook page photo in Stage 1 to extract a ready-to-review question bank automatically.
- **11 Classroom Mechanics & 7 Modern Visual Themes:** Adds **Canvas Letter/Number Tracing** (Preschool/Kindergarten) and **Hands-On Interactive Simulations** (Grades 1-12), two modern visual styles (**Pixel Arcade Retro** and **Modern Clean / Bento UI**), and a toggleable lightweight **Web Audio chiptune BGM**.
- **Clean Math Formatting:** Proper stacked fractions, exponents, and math symbols instead of raw text operators.

### Installation

1. Download and extract `build-games-on-gemini-canvas.zip` from **Releases** (or clone this repo with `git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git`).
2. Open **Gemini**, navigate to **Skills** (Skills Manager), and upload the `build-games-on-gemini-canvas` folder.
3. Make sure the skill is **Enabled**, start a new chat with **Canvas** turned on, and describe the game you want to build.

---

## Repository Structure / Struktur Repository

```text
build-games-on-gemini-canvas/
├── SKILL.md                              # Core v3 skill instructions & 5-stage A-Z workflow
├── README.md                             # Bilingual documentation (ID & EN)
├── LICENSE                               # MIT License
├── assets/
│   ├── preview-tk-balon-warna.jpg        # PAUD/TK example preview
│   ├── preview-sd-petualangan-hitung.jpg # SD Grades 1-3 example preview
│   └── preview-sd-adu-cepat-tim.jpg      # SD Grades 4-6 example preview
└── references/
    ├── jenjang-usia-sekolah.md           # Age-group UI, fast material input & Google Sites guide
    ├── template-mekanik-game.md          # 11 proven classroom mechanics (incl. Tracing & Simulations)
    ├── gaya-visual-dan-art.md            # 7 visual presets (incl. Pixel Arcade & Bento) + Mini Certificate
    └── aturan-teknis-canvas.md           # Google Sites iframe-safe HTML5, SFX+BGM, Teacher Panel & WA Score
```

## License / Lisensi

Released under the [MIT License](LICENSE). Free to use, modify, and share for classrooms and communities.
