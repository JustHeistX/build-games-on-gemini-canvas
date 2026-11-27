# Build Games on Gemini Canvas

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Bilingual Documentation:** [Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

A structured A-to-Z AI skill for designing and building interactive educational games for **preschool, kindergarten, and elementary school children (PAUD, TK, and SD)** directly inside **Gemini Canvas** - no coding experience required.

## Example Games / Contoh Game yang Bisa Dibuat

| PAUD / TK (Ages 3-6) - Tangkap Balon Warna | SD Kelas 1-3 (Grades 1-3) - Petualangan Hitung |
| :---: | :---: |
| ![PAUD/TK Tangkap Balon Warna](assets/preview-tk-balon-warna.jpg) | ![SD Kelas 1-3 Petualangan Hitung Luar Angkasa](assets/preview-sd-petualangan-hitung.jpg) |

**SD Kelas 4-6 (Grades 4-6) - Adu Cepat 2 Tim Proyektor Kelas (Classroom Tug-of-War)**

![SD Kelas 4-6 Adu Cepat 2 Tim Rantai Makanan](assets/preview-sd-adu-cepat-tim.jpg)

---

## Bahasa Indonesia

### Tentang Skill Ini

**Build Games on Gemini Canvas** membantu guru, orang tua, dan pemula non-coding merancang serta membuat game edukasi interaktif anak **PAUD, TK, dan SD (Kelas 1-6)** di Gemini Canvas secara tertata dari awal sampai siap dimainkan di kelas.

### Kenapa Skill Ini Dibuat?

Saat seseorang langsung menulis prompt singkat seperti *"buatin game matematika anak SD"* di Gemini Canvas, hasilnya sering jauh dari harapan karena:

1. **Langsung ngoding tanpa konsep** - AI menebak sendiri aturan mainnya, sehingga game sering terlalu rumit untuk anak atau cuma jadi kuis pilihan ganda yang membosankan.
2. **Aset eksternal sering pecah** - Link gambar atau audio dari internet sering gagal dimuat di pratinjau Canvas.
3. **Kode mudah rusak saat direvisi** - Kode yang terlalu panjang atau diubah besar-besaran sekaligus rawan error atau kembali ke versi lama.

Skill ini memaksa AI bekerja lewat **5 tahap terstruktur** dan wajib meminta persetujuan pengguna dulu sebelum menulis kode.

### Alur Kerja A sampai Z (5 Tahap)

1. **Tahap 1: Gali Ide & Target (Discovery)**
   AI mengajukan 5 pertanyaan singkat tanpa istilah teknis: jenjang usia (PAUD/TK, SD Kelas 1-3, atau SD Kelas 4-6), materi pelajaran, perangkat di kelas (proyektor/TV bareng-bareng atau HP/tablet masing-masing), durasi main, dan tema visual kesukaan anak.
2. **Tahap 2: Pilih Konsep Game (Concepting)**
   AI menawarkan **3 pilihan mekanik game** yang berbeda dan sesuai usia anak, diambil dari 6 pola permainan kelas yang terbukti jalan mulus di Canvas:
   - **Tangkap Jawaban** (klik/ketuk balon, bintang, atau buah yang berisi jawaban benar)
   - **Sortir ke Keranjang** (pilah benda/kata ke 2-3 kategori besar)
   - **Petualangan Peta** (selesaikan pos tantangan untuk membuka harta karun)
   - **Cocokkan Pasangan** (kartu memori terbuka untuk PAUD/TK atau tertutup untuk SD)
   - **Adu Cepat 2 Tim di Kelas** (tarik tambang Tim Merah vs Tim Biru di 1 layar proyektor)
   - **Susun & Rakit Urutan** (susun huruf, angka, atau tahapan proses IPA/Sejarah)
3. **Tahap 3: Blueprint Mini & Bank Soal (Wajib ACC)**
   Sebelum menulis kode, AI menyusun rancangan lengkap yang mudah dibaca: alur layar, aturan skor/bintang yang ramah anak, **daftar soal lengkap beserta kunci jawaban**, serta rencana tampilan dan suara. Guru bisa memeriksa dan mengubah soal dulu sebelum game dibuat.
4. **Tahap 4: Bangun Game di Gemini Canvas**
   AI menghasilkan **satu file HTML mandiri** (HTML + CSS + JavaScript) dengan standar teknis khusus Canvas:
   - Visual 100% dari kode (SVG inline, HTML5 Canvas, CSS art, Emoji) - **nol gambar pecah**.
   - Efek suara ceria bawaan browser (Web Audio API) lengkap dengan tombol Mute/Unmute.
   - Tombol besar ramah sentuh dan huruf besar yang terbaca dari bangku belakang proyektor kelas.
   - Daftar soal dipisahkan rapi di bagian atas kode agar mudah ditambah atau diganti nanti.
5. **Tahap 5: Uji Coba & Revisi Aman**
   AI memberi checklist tes cepat (4 poin) serta panduan meminta revisi **satu perubahan per pesan** agar game tetap stabil.

### Cara Pasang (Install) ke Gemini

#### Cara 1: Upload File ZIP (Paling Mudah)

1. Klik tombol **Code -> Download ZIP** di halaman repository GitHub ini (atau gunakan file `build-games-on-gemini-canvas.zip`).
2. Buka **Gemini**, lalu masuk ke menu **Skills** (Skills Manager).
3. Klik **Upload / Import Skill**, lalu pilih file ZIP atau folder `build-games-on-gemini-canvas`.
4. Pastikan toggle skill sudah **Aktif (Enabled)**.

#### Cara 2: Clone lewat Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Setelah di-clone, upload folder `build-games-on-gemini-canvas` ke menu **Skills** di Gemini.

### Cara Menggunakan & Contoh Prompt

1. Buka chat baru di **Gemini** dan aktifkan fitur **Canvas**.
2. Ceritakan singkat game apa yang ingin kamu buat. AI otomatis akan memandu dari Tahap 1 tanpa langsung memuntahkan kode.

**Contoh prompt siap pakai:**

- *"Aku mau bikin game mengenal warna dan bentuk untuk anak TK B yang dimainkan bareng-bareng di proyektor kelas."*
- *"Bantu aku bikin game matematika penjumlahan 1 sampai 20 untuk anak kelas 2 SD yang bisa dimainkan di HP/tablet."*
- *"Aku mau buat permainan kelas adu cepat 2 tim tentang rantai makanan untuk anak kelas 5 SD."*

### Tips Revisi Supaya Game Tidak Rusak

Setelah game jadi di Gemini Canvas, kalau ada yang ingin diubah, minta **satu hal per pesan**, misalnya:

- *"Perlambat kecepatan jatuhnya balon supaya lebih santai buat anak TK."*
- *"Ganti 5 soal terakhir jadi materi perkalian 2 sampai 5."*
- *"Perbesar ukuran huruf soalnya supaya lebih jelas di proyektor."*

---

## English

### About This Skill

**Build Games on Gemini Canvas** guides teachers, parents, and non-technical beginners through a clear A-to-Z workflow to plan and build interactive educational games for **preschool, kindergarten, and elementary school students (ages 3-12)** in **Gemini Canvas**.

### Why Use This Skill?

Prompting Gemini Canvas directly with a one-liner like *"make a math game for 2nd graders"* often flops because:

1. **Coding before planning** - The AI guesses the rules, producing generic multiple-choice quizzes or games that are too hard for kids.
2. **Broken external assets** - External image or audio URLs frequently fail to load inside Canvas.
3. **Fragile revisions** - Overly long files or bundled multi-change prompts can break working code or revert changes.

This skill enforces a **5-stage checkpoint workflow** where the AI aligns on concept, rules, and question banks with you before writing any code.

### A-to-Z Workflow (5 Stages)

1. **Stage 1: Discovery (5 Simple Questions)**
   The AI asks 5 plain-language questions: age group (Preschool/Kindergarten, Grades 1-3, or Grades 4-6), subject/topic, classroom setup (shared projector/TV vs. individual phones/tablets), session length, and preferred kid-friendly theme.
2. **Stage 2: Concepting (Pick 1 of 3 Mechanics)**
   The AI proposes **3 distinct classroom game concepts** tailored to the child's age from 6 proven Canvas-friendly mechanics:
   - **Catch / Pop the Right One** (tap moving balloons, stars, or fruits with the right answer)
   - **Category Sorter** (sort cards into 2-3 big baskets)
   - **Adventure Map** (progress across checkpoints to reach a treasure chest)
   - **Memory / Pair Match** (open cards for younger kids, flipped cards for older grades)
   - **Classroom Team Battle** (2-team tug-of-war on a single classroom projector)
   - **Sequence / Word Builder** (tap blocks in order to build words, numbers, or science cycles)
3. **Stage 3: Mini Blueprint & Question Bank (Approval Gate)**
   Before coding, the AI presents a readable Game Design Document covering screen flow, kid-friendly reward/retry rules, the **complete list of questions and answer keys**, and visual/audio plans. Code generation only starts after your approval.
4. **Stage 4: Single-File Gemini Canvas Build**
   The AI outputs a **100% self-contained single HTML file** (HTML + CSS + Vanilla JS):
   - Zero external image or audio URLs (uses inline SVG, HTML5 Canvas, CSS shapes, and emojis).
   - Built-in Web Audio API sound effects with a Mute/Unmute toggle.
   - Large touch-friendly buttons and high-contrast projector-readable typography that fits cleanly in one viewport without awkward scrolling.
   - Clean `QUESTIONS` array at the top of the script for effortless future edits.
5. **Stage 5: Quick Playtest & Safe Revisions**
   The AI provides a 4-point playtest checklist and reminds you to request **one small change per message** so Canvas edits stay clean and stable.

### Installation

#### Option 1: Upload ZIP (Recommended)

1. Click **Code -> Download ZIP** on this GitHub repository (or use the provided `build-games-on-gemini-canvas.zip` package).
2. Open **Gemini** and go to the **Skills** menu (Skills Manager).
3. Select **Upload / Import Skill** and choose the ZIP file or the `build-games-on-gemini-canvas` folder.
4. Make sure the skill is **Enabled**.

#### Option 2: Clone via Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Then upload the cloned `build-games-on-gemini-canvas` folder via the **Skills** menu in Gemini.

### Usage & Example Prompts

1. Start a new chat in **Gemini** and turn on **Canvas**.
2. Describe the educational game you want to make. The AI will guide you step by step from Stage 1.

**Example prompts:**

- *"I want to build a color and shape recognition game for kindergarteners to play together on our classroom projector."*
- *"Help me create a 2nd-grade addition game (1 to 20) that students can play on tablets."*
- *"Let's make a 2-team classroom review game about food chains for 5th graders."*

### Safe Revision Tips

Once your game is running in Gemini Canvas, request **one focused tweak per message**, for example:

- *"Slow down the falling balloons so kindergarteners have more time to tap."*
- *"Replace the last 5 questions with multiplication facts from 2 to 5."*
- *"Increase the question font size so students in the back row can read it clearly."*

---

## Repository Structure / Struktur Repository

```text
build-games-on-gemini-canvas/
├── SKILL.md                              # Core skill instructions & 5-stage A-Z workflow
├── README.md                             # Bilingual documentation (ID & EN)
├── LICENSE                               # MIT License
├── assets/
│   ├── preview-tk-balon-warna.jpg        # PAUD/TK example preview
│   ├── preview-sd-petualangan-hitung.jpg # SD Grades 1-3 example preview
│   └── preview-sd-adu-cepat-tim.jpg      # SD Grades 4-6 example preview
└── references/
    ├── jenjang-paud-tk-sd.md             # Age-group UI, difficulty & classroom guidelines
    ├── template-mekanik-game.md          # 6 proven classroom game mechanics
    └── aturan-teknis-canvas.md           # Single-file HTML5 & Web Audio API standards
```

## License / Lisensi

Released under the [MIT License](LICENSE). Free to use, modify, and share for classrooms and communities.
