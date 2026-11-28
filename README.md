# Build Games on Gemini Canvas (v2)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Bilingual Documentation:** [Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

A structured A-to-Z AI skill for designing and building interactive educational games for **school classrooms (PAUD, TK, SD, up to SMP/SMA)** directly inside **Gemini Canvas** - complete with art direction, kid-friendly game feel, built-in sound, and a Teacher Control Panel. No coding experience required.

## Example Games / Contoh Game yang Bisa Dibuat

| PAUD / TK (Ages 3-6) - Tangkap Balon Warna | SD Kelas 1-3 (Grades 1-3) - Petualangan Hitung |
| :---: | :---: |
| ![PAUD/TK Tangkap Balon Warna](assets/preview-tk-balon-warna.jpg) | ![SD Kelas 1-3 Petualangan Hitung Luar Angkasa](assets/preview-sd-petualangan-hitung.jpg) |

**SD Kelas 4-6 & SMP/SMA - Adu Cepat 2 Tim Proyektor Kelas (Classroom Tug-of-War)**

![SD Kelas 4-6 Adu Cepat 2 Tim Rantai Makanan](assets/preview-sd-adu-cepat-tim.jpg)

---

## Bahasa Indonesia

### Tentang Skill Ini (Versi 2)

**Build Games on Gemini Canvas v2** membantu guru, orang tua, dan pemula non-coding merancang serta membuat game edukasi interaktif untuk **PAUD, TK, SD, hingga SMP/SMA** di Gemini Canvas secara tertata dari awal sampai siap dimainkan di kelas.

### Apa yang Baru di v2?

- **Panduan Art & Rasa Main (*Game Feel*):** 5 preset palet warna & latar tematik (Taman Ceria, Luar Angkasa, Bawah Laut, Dapur Kue, Ruang Detektif), tombol 3D empuk yang terasa tertekan saat diklik, maskot SVG yang bereaksi, dan efek konfeti—bukan lagi tampilan kotak datar seperti formulir web biasa.
- **9 Mekanik Game Kelas:** Ditambah 3 mekanik baru untuk SD atas & SMP/SMA (*Papan Kuis Jeopardy Kelas*, *Escape Room / Kode Rahasia*, dan *Cerita Bercabang / Studi Kasus*).
- **Panel Kontrol Guru & Evaluasi:** Opsi tombol **Fullscreen**, fitur **Edit Soal langsung di dalam game** tanpa menyentuh kode (tersimpan otomatis di browser), dan **Rekap Jawaban Salah** di layar akhir.
- **Suara Baca Soal Otomatis (PAUD/TK):** Bantuan pembaca teks bahasa Indonesia bawaan browser (Web Speech API) untuk anak yang belum lancar membaca.
- **Cakupan Jenjang Lebih Luas:** Kini mencakup PAUD/TK, SD Kelas 1-3, SD Kelas 4-6, hingga SMP/SMA/SMK.

### Alur Kerja A sampai Z (5 Tahap)

1. **Tahap 1: Gali Ide & Target (Discovery)**
   AI mengajukan 5 pertanyaan singkat tanpa istilah teknis: jenjang usia, mata pelajaran/topik, perangkat di kelas (proyektor/TV atau HP/tablet), durasi & kebutuhan fitur guru, serta tema visual kesukaan siswa.
2. **Tahap 2: Pilih Konsep Game & Arah Visual (Concepting)**
   AI menawarkan **3 pilihan konsep game** yang berbeda beserta tema visualnya dari 9 katalog mekanik kelas:
   - **Tangkap Jawaban** (klik/ketuk balon, bintang, atau buah yang bergerak pelan)
   - **Sortir ke Keranjang** (pilah benda/kata/konsep ke 2-3 kategori besar)
   - **Petualangan Peta** (selesaikan pos tantangan menuju peti harta karun)
   - **Cocokkan Pasangan** (kartu terbuka untuk PAUD/TK, kartu tertutup untuk SD/SMP)
   - **Adu Cepat 2 Tim di Kelas** (tarik tambang Tim Merah vs Tim Biru di proyektor)
   - **Susun & Rakit Urutan** (susun huruf, angka, atau tahapan proses/kronologi)
   - **Papan Kuis Jeopardy Kelas** (pilih kategori & poin 100-300 bareng di proyektor)
   - **Escape Room / Buka Kunci Rahasia** (pecahkan teka-teki untuk dapat kode gembok)
   - **Cerita Bercabang / Studi Kasus** (ambil keputusan dalam skenario nyata)
3. **Tahap 3: Blueprint Mini & Bank Soal (Wajib ACC)**
   AI menyusun alur layar, arah visual & animasi, aturan skor ramah usia, **daftar soal lengkap beserta kunci jawaban**, serta fitur Panel Guru. Kode baru ditulis setelah kamu menyetujuinya.
4. **Tahap 4: Bangun Game di Gemini Canvas**
   AI menghasilkan **satu file HTML mandiri** (HTML + CSS + JavaScript) tanpa link gambar atau audio eksternal, lengkap dengan tombol 3D empuk, suara Web Audio API + tombol Mute, Web Speech API (untuk PAUD/TK), serta Panel Guru bila diminta.
5. **Tahap 5: Uji Coba & Revisi Aman**
   AI memberi checklist tes cepat (4 poin) dan panduan meminta revisi **satu perubahan per pesan** agar kode tetap stabil.

### Cara Pasang (Install) ke Gemini

#### Cara 1: Upload File ZIP (Paling Mudah)

1. Download file `build-games-on-gemini-canvas.zip` dari halaman **Releases** atau klik **Code -> Download ZIP** di repository ini.
2. Buka **Gemini**, lalu masuk ke menu **Skills** (Skills Manager).
3. Klik **Upload / Import Skill**, lalu pilih file ZIP atau folder `build-games-on-gemini-canvas`.
4. Pastikan status skill dalam keadaan **Aktif (Enabled)**.

#### Cara 2: Clone lewat Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Setelah di-clone, upload folder `build-games-on-gemini-canvas` ke menu **Skills** di Gemini.

### Contoh Prompt Siap Pakai

Buka chat baru di **Gemini**, aktifkan fitur **Canvas**, lalu coba salah satu prompt ini:

- *"Aku mau bikin game mengenal warna dan bentuk untuk anak TK B yang ada suara bacaan soalnya dan dimainkan di TV kelas."*
- *"Bantu aku bikin game matematika penjumlahan 1 sampai 20 untuk anak kelas 2 SD tema luar angkasa, lengkap dengan tombol edit soal buat guru."*
- *"Aku mau buat permainan kelas papan kuis Jeopardy tentang IPA dan IPS untuk anak kelas 6 SD di proyektor."*
- *"Bikin game Escape Room logika sejarah kemerdekaan untuk kelas 8 SMP yang dimainkan berkelompok."*

---

## English

### About This Skill (Version 2)

**Build Games on Gemini Canvas v2** guides teachers, parents, and non-technical beginners through a structured A-to-Z workflow to plan and build interactive educational games for **preschool, kindergarten, elementary, and secondary school classrooms (PAUD, TK, SD, SMP/SMA)** in **Gemini Canvas**.

### What's New in v2?

- **Art Direction & Game Feel Guide:** 5 ready-to-use classroom color palettes and thematic scenes, cushioned 3D tactile buttons that visibly press down, expressive SVG mascots, and confetti celebrations instead of flat web forms.
- **9 Proven Classroom Mechanics:** Expanded with 3 upper-grade mechanics (*Classroom Jeopardy Board*, *Escape Room / Code Breaker*, and *Branching Case Study*).
- **Teacher Control Panel & Recap:** Optional **Fullscreen** button, an in-game **Question Editor** saved to `localStorage` (edit questions without touching code), and an end-of-game **Missed Questions Recap**.
- **Built-in Read-Aloud Support (Preschool/Kindergarten):** Web Speech API voice button so early learners who are still learning to read can play independently.
- **Broader Grade Coverage:** Covers Preschool/Kindergarten, Grades 1-3, Grades 4-6, and Middle/High School.

### A-to-Z Workflow (5 Stages)

1. **Stage 1: Discovery (5 Simple Questions)**
   The AI asks 5 plain-language questions: grade/age group, subject and topic, classroom device setup (shared projector/TV vs. individual phones/tablets), session length and Teacher Panel preferences, and visual theme.
2. **Stage 2: Concepting + Art Direction (Pick 1 of 3)**
   The AI proposes **3 distinct classroom game concepts** paired with thematic art styles from 9 Canvas-tested mechanics (Catch/Pop, Category Sorter, Adventure Map, Memory Match, 2-Team Tug-of-War, Sequence Builder, Jeopardy Board, Escape Room, and Branching Story).
3. **Stage 3: Mini Blueprint & Question Bank (Approval Gate)**
   Before coding, the AI outlines screen flow, art & game feel, age-appropriate feedback rules, the **complete question bank and answer keys**, and Teacher Panel options. Code generation begins only after your approval.
4. **Stage 4: Single-File Gemini Canvas Build**
   The AI builds a **100% self-contained single HTML file** with zero external asset URLs, cushioned 3D tactile buttons, Web Audio API SFX + Mute toggle, optional Web Speech API read-aloud, and Teacher Panel features.
5. **Stage 5: Quick Playtest & Safe Revisions**
   The AI gives a 4-point playtest checklist and reminds you to request **one focused tweak per message** so Canvas edits stay clean and stable.

### Installation

#### Option 1: Upload ZIP (Recommended)

1. Download `build-games-on-gemini-canvas.zip` from **Releases** or click **Code -> Download ZIP** on this repository.
2. Open **Gemini** and go to **Skills** (Skills Manager).
3. Select **Upload / Import Skill** and choose the ZIP file or `build-games-on-gemini-canvas` folder.
4. Make sure the skill is **Enabled**.

#### Option 2: Clone via Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Then upload the cloned folder via the **Skills** menu in Gemini.

### Example Prompts

Open a new **Gemini** chat with **Canvas** enabled and try:

- *"I want to build a color and shape recognition game for kindergarteners with a read-aloud speaker button for our classroom TV."*
- *"Help me create a 2nd-grade space addition game with a Teacher Question Editor so I can swap questions later."*
- *"Let's make a classroom Jeopardy board game for 6th-grade science review on a projector."*

---

## Repository Structure / Struktur Repository

```text
build-games-on-gemini-canvas/
├── SKILL.md                              # Core v2 skill instructions & 5-stage A-Z workflow
├── README.md                             # Bilingual documentation (ID & EN)
├── LICENSE                               # MIT License
├── assets/
│   ├── preview-tk-balon-warna.jpg        # PAUD/TK example preview
│   ├── preview-sd-petualangan-hitung.jpg # SD Grades 1-3 example preview
│   └── preview-sd-adu-cepat-tim.jpg      # SD Grades 4-6 example preview
└── references/
    ├── jenjang-usia-sekolah.md           # Age-group UI, difficulty & classroom guide (PAUD-SMA)
    ├── template-mekanik-game.md          # 9 proven classroom game mechanics
    ├── gaya-visual-dan-art.md            # 5 color palettes, 3D tactile buttons, mascots & game feel
    └── aturan-teknis-canvas.md           # Single-file HTML5, Web Audio/Speech API & Teacher Panel
```

## License / Lisensi

Released under the [MIT License](LICENSE). Free to use, modify, and share for classrooms and communities.