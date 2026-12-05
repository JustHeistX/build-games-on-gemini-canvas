# Build Games on Gemini Canvas

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Bilingual Documentation:** [Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

A structured A-to-Z AI skill for designing and building interactive educational games for **preschool, kindergarten, elementary, and secondary school classrooms (PAUD, TK, SD, SMP/SMA)** inside **Gemini Canvas** and ready to embed on **Google Sites** — no coding experience required.

## Example Games / Contoh Game yang Bisa Dibuat

| PAUD / TK (Ages 3-6) - Tangkap Balon Warna | SD Kelas 1-3 (Grades 1-3) - Petualangan Hitung |
| :---: | :---: |
| ![PAUD/TK Tangkap Balon Warna](assets/preview-tk-balon-warna.jpg) | ![SD Kelas 1-3 Petualangan Hitung Luar Angkasa](assets/preview-sd-petualangan-hitung.jpg) |

**SD Kelas 4-6 & SMP/SMA - Adu Cepat 2 Tim Proyektor Kelas (Classroom Tug-of-War)**

![SD Kelas 4-6 Adu Cepat 2 Tim Rantai Makanan](assets/preview-sd-adu-cepat-tim.jpg)

---

## Bahasa Indonesia

### Tentang Skill Ini

**Build Games on Gemini Canvas** adalah panduan kerja lengkap dari A sampai Z untuk membantu guru, orang tua, dan pemula non-coding merancang serta membuat game edukasi interaktif di **Gemini Canvas**.

Hasil akhirnya berupa **satu file HTML mandiri** yang langsung bisa dimainkan di proyektor kelas, HP/tablet siswa, maupun ditempel ke halaman **Google Sites** sekolah tanpa perlu server, tanpa database, dan tanpa aset eksternal yang rawan pecah.

### Masalah yang Diselesaikan

Saat seseorang langsung menulis prompt singkat seperti *"buatin game matematika anak SD"* di Gemini Canvas, hasilnya sering gagal karena:

1. **Langsung ngoding tanpa konsep** - AI menebak sendiri aturannya, sehingga game sering terlalu rumit untuk usia anak atau hanya jadi kuis pilihan ganda yang membosankan.
2. **Tampilan datar & aset pecah** - Tampilan sering terlihat seperti formulir web biasa, atau link gambar/audio dari luar gagal dimuat di Canvas.
3. **Rentan error di Google Sites & saat direvisi** - Fitur penyimpanan atau Fullscreen sering crash saat ditempel ke Google Sites, dan revisi mendadak sering merusak kode yang sudah jadi.

### Fitur Lengkap

- **Alur Terpandu 5 Tahap (Wajib ACC sebelum ngoding):** AI tidak akan langsung memuntahkan kode. Kamu dipandu dari gali ide, pilih konsep, cek blueprint & seluruh daftar soal, baru kemudian pembuatan game.
- **Jalur Cepat dari Materi / RPP / Foto Buku:** Tidak perlu ketik soal satu-satu. Cukup tempel ringkasan bab, RPP, daftar kosakata, atau unggah foto halaman buku paket di awal, AI otomatis mengekstrak bank soalnya.
- **Cakupan Lengkap 4 Jenjang Sekolah:** Aturan desain, ukuran tombol, panjang teks, dan tingkat kesulitan otomatis menyesuaikan **PAUD/TK (3-6 tahun)**, **SD Kelas 1-3**, **SD Kelas 4-6**, hingga **SMP/SMA/SMK**.
- **11 Mekanik Game Kelas Teruji:**
  1. **Tangkap Jawaban** - Ketuk balon, bintang, atau buah bergerak yang berisi jawaban benar.
  2. **Sortir ke Keranjang** - Pilah benda, kata, atau konsep ke 2-3 kategori besar.
  3. **Petualangan Peta** - Karakter melompat melewati pos tantangan menuju peti harta karun.
  4. **Cocokkan Pasangan** - Kartu memori terbuka (PAUD/TK) atau tertutup bernomor (SD/SMP).
  5. **Adu Cepat 2 Tim di Kelas** - Arena tarik tambang Tim Merah vs Tim Biru di 1 layar proyektor.
  6. **Susun & Rakit Urutan** - Klik balok berurutan untuk menyusun kata, angka, atau tahapan proses.
  7. **Papan Kuis Jeopardy Kelas** - Papan kategori dan poin 100-300 untuk review bab bareng sekelas.
  8. **Escape Room / Buka Kunci Rahasia** - Pecahkan teka-teki untuk mengumpulkan digit kode pintu keluar.
  9. **Cerita Bercabang / Studi Kasus** - Siswa mengambil keputusan dalam skenario nyata dengan konsekuensi langsung.
  10. **Papan Tulis / Tracing Huruf & Angka** - Anak PAUD/TK menebalkan garis huruf, angka, atau bentuk langsung pakai jari/mouse.
  11. **Simulasi & Eksplorasi Interaktif** - Manipulasi objek langsung (memutar jam dinding, mengatur pecahan pizza, timbangan angka, atau rangkaian listrik sederhana).
- **7 Gaya Visual Modern & *Game Feel*:** Pilihan tema **Taman Ceria**, **Petualangan Luar Angkasa**, **Bawah Laut Segar**, **Dapur Kue & Pasar Seru**, **Ruang Detektif / Laboratorium**, **Pixel Arcade Retro**, dan **Modern Clean / Bento UI** — lengkap dengan tombol 3D empuk yang terasa tertekan, maskot SVG yang bereaksi, bilah progres, dan efek konfeti.
- **Audio Lengkap 100% Mandiri:** Efek suara ceria (Web Audio API) + musik latar (BGM) chiptune ringan dengan tombol mute terpisah, plus **tombol Speaker pembaca soal bahasa Indonesia** (Web Speech API) untuk anak PAUD/TK yang belum lancar membaca.
- **Panel Kontrol Guru & Evaluasi:** Opsi tombol **Fullscreen aman**, modal **Edit Soal langsung di dalam game** tanpa menyentuh kode (dengan tombol Reset ke Soal Awal), serta **Rekap Jawaban Salah** di layar akhir agar guru tahu materi yang perlu dibahas ulang.
- **Siap Google Sites, Kirim Skor WA, & Sertifikat Mini:**
  - **Iframe-Safe Google Sites:** Penyimpanan `localStorage` dilindungi `try/catch` + cadangan memori, Fullscreen punya mode fokus cadangan, dan tinggi layout fleksibel anti terpotong.
  - **Kirim Skor ke WhatsApp Guru (Tanpa Server):** Siswa isi nama lalu klik kirim di layar akhir untuk membuka pesan WA berisi nama, skor, dan soal yang salah (tersedia juga tombol Salin Rekap).
  - **Sertifikat Mini Siap Cetak/PDF:** Kartu sertifikat berbingkai di layar akhir berisi nama siswa, judul game, bintang/skor, dan tanggal otomatis.
- **Standar Teknis Anti-Error:** Satu file HTML mandiri, nol URL gambar/audio eksternal, format Matematika bersih (pecahan bertumpuk, pangkat, simbol `&times;`/`&divide;`), anti klik ganda, dan data soal terpisah rapi di `DEFAULT_QUESTIONS`.

### Alur Kerja A sampai Z (5 Tahap)

1. **Tahap 1: Gali Ide & Target (atau Jalur Cepat Materi)**
   Kirim langsung ringkasan materi/foto buku, atau jawab 5 pertanyaan singkat: jenjang usia, mata pelajaran/topik, tempat tayang (proyektor, HP, atau Google Sites), fitur tambahan yang diinginkan, dan tema visual.
2. **Tahap 2: Pilih Konsep Game & Arah Visual (Concepting)**
   AI menawarkan **3 pilihan konsep game** yang berbeda dari 11 mekanik teruji beserta preset gaya visualnya. Kamu tinggal pilih satu atau gabungkan bagian yang disukai.
3. **Tahap 3: Blueprint Mini & Bank Soal (Wajib ACC)**
   AI menyusun alur layar, rencana visual/audio, aturan skor ramah usia, **daftar soal lengkap beserta kunci jawaban**, serta fitur kelas. Kode baru dibuat setelah kamu menyetujuinya.
4. **Tahap 4: Bangun Game di Gemini Canvas**
   AI menghasilkan satu file HTML lengkap, responsif, estetik, dan siap main langsung di pratinjau Gemini Canvas.
5. **Tahap 5: Uji Coba, Pasang ke Google Sites, & Revisi Aman**
   AI memberi checklist tes cepat, panduan 3 langkah menempelkan game ke Google Sites, dan tips meminta revisi satu per satu agar kode tetap stabil.

### Cara Pasang (Install) ke Gemini

#### Cara 1: Upload dari Paket ZIP (Paling Mudah)

1. Download file `build-games-on-gemini-canvas.zip` dari halaman **Releases** (atau klik **Code -> Download ZIP**), lalu ekstrak file ZIP-nya.
2. Buka **Gemini**, lalu masuk ke menu **Skills** (Skills Manager).
3. Klik **Upload / Import Skill**, lalu pilih folder `build-games-on-gemini-canvas`.
4. Pastikan toggle skill dalam keadaan **Aktif (Enabled)**.

#### Cara 2: Clone lewat Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Setelah di-clone, upload folder `build-games-on-gemini-canvas` ke menu **Skills** di Gemini.

### Cara Menempelkan Game ke Google Sites

1. Setelah game selesai dibuat di **Gemini Canvas**, salin seluruh kode HTML-nya.
2. Buka **Google Sites**, klik menu **Halaman (Pages) -> Tanda `+` -> Sematkan halaman penuh (Full page embed)** agar game tampil lega satu layar penuh (atau menu **Sisipkan -> Sematkan kode** bila ingin ditaruh di tengah halaman).
3. Pilih tab **Sematkan kode (Embed code)**, tempel kode HTML game, klik **Berikutnya -> Sisipkan**, lalu klik **Publikasikan**.

### Contoh Prompt Siap Pakai

Buka chat baru di **Gemini**, aktifkan fitur **Canvas**, lalu coba salah satu prompt ini:

- *"Aku mau bikin game tracing menebalkan huruf A sampai E untuk anak PAUD yang ada suara bacaannya dan bisa ditempel ke Google Sites."*
- *"Bantu aku bikin game simulasi membaca jam dinding untuk anak kelas 2 SD, lengkap dengan Sertifikat Mini di akhir game."*
- *"Ini ringkasan materi pecahan kelas 4 SD [tempel materi]. Tolong buatkan game gaya Pixel Arcade Retro yang ada tombol Kirim Skor ke WhatsApp guru."*
- *"Bikin game Escape Room studi kasus IPS untuk kelas 8 SMP gaya Modern Clean untuk dimainkan di proyektor kelas."*

### Tips Revisi Supaya Game Tidak Rusak

Setelah game jadi di Gemini Canvas, minta **satu perubahan per pesan** agar kode tetap stabil, misalnya:

- *"Perlambat kecepatan jatuhnya balon supaya lebih santai buat anak TK."*
- *"Ganti 5 soal terakhir jadi materi perkalian 2 sampai 5."*
- *"Perbesar ukuran huruf soalnya supaya terbaca dari bangku belakang proyektor."*

---

## English

### About This Skill

**Build Games on Gemini Canvas** is a complete A-to-Z workflow skill that helps teachers, parents, and non-technical beginners design and build interactive educational games inside **Gemini Canvas**.

Every game is generated as a **100% self-contained single HTML file** ready to play on classroom projectors, student phones/tablets, or embedded directly into **Google Sites** — with zero external asset links, zero backend servers, and zero broken images.

### Problems It Solves

Prompting Gemini Canvas directly with a one-liner like *"make a math game for 2nd graders"* often flops because:

1. **Coding before planning** - The AI guesses rules and difficulty, producing generic multiple-choice quizzes or games too complex for the target age.
2. **Flat visuals & broken assets** - Games look like plain web forms, or external image/audio URLs fail to load in Canvas.
3. **Google Sites & revision breakage** - Unprotected `localStorage`/Fullscreen calls break in Google Sites iframes, and multi-change prompts corrupt working code.

### Complete Feature Overview

- **5-Stage Guided Workflow (Approval Gate Before Coding):** Guides you through discovery, concepting, full blueprint + question bank review, Canvas build, and playtesting before writing a single line of code.
- **Fast Material / Lesson Plan / Textbook Photo Input:** Paste lesson notes, vocabulary lists, or upload a textbook page photo in Stage 1 to automatically extract a grade-appropriate question bank.
- **4 Age-Tailored School Levels:** Automatically adapts button sizing, readability, timers, and feedback tone for **Preschool/Kindergarten (ages 3-6)**, **Grades 1-3**, **Grades 4-6**, and **Middle/High School**.
- **11 Proven Classroom Game Mechanics:**
  1. **Catch / Pop the Right One** - Tap moving balloons, stars, or fruits with the right answer.
  2. **Category Sorter** - Sort items, words, or concepts into 2-3 large baskets.
  3. **Adventure Map** - Move a mascot across checkpoints toward a treasure chest.
  4. **Memory / Pair Match** - Open cards (early learners) or numbered flipped cards (older grades).
  5. **Classroom Team Battle (Tug-of-War)** - 2-team projector battle (Red vs. Blue) on one screen.
  6. **Sequence / Word Builder** - Tap blocks in order to spell words, order numbers, or build science/history sequences.
  7. **Classroom Jeopardy Board** - Category-and-points grid (100-300) for whole-class chapter reviews.
  8. **Escape Room / Code Breaker** - Solve puzzles to unlock digits and open the exit lock.
  9. **Branching Story / Case Study** - Decision-making scenarios with immediate educational consequences.
  10. **Canvas Letter & Number Tracing** - Touch/mouse tracing pad with guide dots for Preschool/Kindergarten.
  11. **Hands-On Interactive Simulations** - Direct object manipulation (analog clocks, pizza fractions, balance scales, simple circuits).
- **7 Modern Visual Styles & Game Feel:** Includes **Cheerful Park**, **Space Adventure**, **Fresh Underwater**, **Bakery & Market**, **Detective / Lab**, **Pixel Arcade Retro**, and **Modern Clean / Bento UI** — complete with cushioned 3D tactile buttons, reactive SVG mascots, progress bars, and confetti effects.
- **100% Built-In Audio:** Web Audio API sound effects + lightweight toggleable chiptune BGM (independent mute buttons), plus a **Read-Aloud Speaker button** (Web Speech API) for early learners.
- **Teacher Control Panel & Assessment:** Optional **safe Fullscreen**, an in-game **Question Editor** (edit/add questions without touching code + Reset to Defaults), and an end-screen **Missed Questions Recap**.
- **Google Sites Ready, WhatsApp Score Share, & Mini Certificates:**
  - **Iframe-Safe Google Sites:** Protected `localStorage` with in-memory fallback, safe Fullscreen focus-mode fallback, and flexible viewport sizing.
  - **Zero-Backend WhatsApp Score Reporting:** Students enter their name and send a formatted score + missed-questions summary straight to their teacher via WhatsApp (plus Copy Summary fallback).
  - **Printable Mini Certificates:** Framed end-screen award card with student name, game title, stars/score, automatic date, and clean print/PDF layout.
- **Anti-Error Technical Standards:** Single-file HTML5, zero external image/audio URLs, clean math formatting (stacked fractions, exponents, proper `&times;`/`&divide;` symbols), double-click guards, and a cleanly separated `DEFAULT_QUESTIONS` array.

### A-to-Z Workflow (5 Stages)

1. **Stage 1: Discovery (or Fast Material Input)** - Paste lesson notes/textbook photos or answer 5 plain-language questions covering grade level, topic, display setup (projector, mobile, or Google Sites), optional classroom features, and visual theme.
2. **Stage 2: Concepting + Art Direction** - Choose 1 of 3 tailored concepts from the 11 mechanics and 7 visual presets.
3. **Stage 3: Mini Blueprint & Question Bank (Approval Gate)** - Review screen flow, art/audio plan, rules, and every question + answer key before coding begins.
4. **Stage 4: Single-File Gemini Canvas Build** - Generates a complete, responsive, self-contained HTML5 game ready to run in Gemini Canvas.
5. **Stage 5: Playtest, Google Sites Embed, & Safe Revisions** - Provides a 4-point playtest checklist, 3-step Google Sites embed guide, and safe one-tweak-per-message revision tips.

### Installation

#### Option 1: Upload from ZIP (Recommended)

1. Download `build-games-on-gemini-canvas.zip` from **Releases** (or click **Code -> Download ZIP**) and extract it.
2. Open **Gemini** and navigate to **Skills** (Skills Manager).
3. Click **Upload / Import Skill** and select the `build-games-on-gemini-canvas` folder.
4. Make sure the skill is **Enabled**.

#### Option 2: Clone via Git

```bash
git clone https://github.com/JustHeistX/build-games-on-gemini-canvas.git
```

Upload the cloned `build-games-on-gemini-canvas` folder via the **Skills** menu in Gemini.

### Embedding Your Game in Google Sites

1. Copy the full HTML code generated in **Gemini Canvas**.
2. In **Google Sites**, go to **Pages -> `+` -> Full page embed** (or **Insert -> Embed** to place it inside an existing page).
3. Switch to the **Embed code** tab, paste the HTML code, click **Next -> Insert**, and click **Publish**.

### Example Prompts

Start a new **Gemini** chat with **Canvas** turned on and try:

- *"I want to build a letter-tracing game (A to E) for preschoolers with read-aloud audio that works smoothly on Google Sites."*
- *"Help me create an interactive analog clock simulation game for 2nd graders with a printable Mini Certificate at the end."*
- *"Here are my 4th-grade fraction notes [paste notes]. Turn them into a Pixel Arcade Retro game with a WhatsApp score button for the teacher."*
- *"Let's build a Modern Clean Escape Room case-study game for 8th-grade social studies to play on our classroom projector."*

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
├── README.md                             # Complete bilingual documentation (ID & EN)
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
