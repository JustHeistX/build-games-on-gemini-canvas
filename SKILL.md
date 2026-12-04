---
name: build-games-on-gemini-canvas
description: Merancang dan membangun game edukasi interaktif untuk anak sekolah (PAUD, TK, SD, hingga SMP/SMA) yang siap dimainkan di Gemini Canvas dan siap ditempel ke Google Sites dari A sampai Z, lengkap dengan jalur cepat dari materi atau foto buku, arah visual modern, suara dan BGM, panel guru, kirim skor ke WA, dan sertifikat mini. Gunakan skill ini setiap kali pengguna ingin membuat game anak sekolah, game edukasi, permainan kelas, media belajar interaktif, kuis seru, game untuk Google Sites, atau meminta bantuan merancang konsep, tampilan art, alur, dan kode game di Gemini Canvas.
---
# Build Games on Gemini Canvas (v3)

Panduan terstruktur dari A sampai Z untuk membantu guru, orang tua, atau pemula merancang dan membangun game edukasi sekolah (PAUD, TK, SD, hingga SMP/SMA) di Gemini Canvas agar konsepnya tertata, visualnya hidup dan modern, aman ditempel ke Google Sites, dan langsung siap dipakai di kelas tanpa error.

## Kapan Skill Ini Digunakan

- Pengguna ingin membuat game edukasi untuk PAUD, TK, SD, atau SMP/SMA.
- Pengguna ingin membuat permainan kelas interaktif untuk proyektor, HP/tablet, atau untuk ditempel ke portal **Google Sites**.
- Pengguna mengirim ringkasan materi, RPP, daftar kosakata, atau foto halaman buku paket untuk diubah menjadi game interaktif.
- Pengguna masih bingung merancang konsep, mekanik, gaya visual, atau alur soal sebelum mulai membuat kode.
- Pengguna ingin memperbaiki atau mempercantik game Canvas yang sebelumnya gagal, kaku, atau tidak sesuai harapan.

## Prinsip Utama

1. **Jangan langsung membuat kode di awal.** Selalu ajak pengguna melewati Tahap 1 sampai Tahap 3 terlebih dahulu agar konsep, gaya visual, dan daftar soal benar-benar matang. Kecuali pengguna sudah menyertakan blueprint lengkap beserta daftar soalnya dan meminta langsung dibuatkan kode.
2. **Gunakan bahasa sederhana tanpa istilah teknis.** Anggap pengguna adalah guru atau pemula non-coding. Hindari istilah seperti "state management", "DOM", "iframe sandbox", atau "FPS" saat berdiskusi.
3. **Satu tahap selesai, baru lanjut.** Di akhir Tahap 1, Tahap 2, dan Tahap 3, selalu berhenti dan minta persetujuan pengguna sebelum masuk ke tahap berikutnya.
4. **Materi belajar menyatu dengan permainan.** Hindari kuis pilihan ganda yang membosankan. Jadikan materi pelajaran sebagai bagian dari aksi bermain.
5. **100% mandiri dan siap Google Sites.** Kode game wajib berupa satu file HTML mandiri (HTML + CSS + JavaScript) tanpa ketergantungan gambar atau audio eksternal, dan aman dijalankan baik di Gemini Canvas maupun di dalam halaman *Embed* Google Sites.

## Alur Kerja A sampai Z (5 Tahap)

### Tahap 1: Gali Ide dan Target (Discovery atau Jalur Cepat Materi)

Ada dua jalur masuk di Tahap 1:

- **Jalur Cepat (jika pengguna langsung menempelkan teks materi, RPP, daftar soal, atau mengunggah foto halaman buku):** Ekstrak poin-poin materi utamanya secara ringkas, lalu cukup tanyakan hal yang belum disebutkan saja (misalnya jenjang kelas, perangkat main, dan apakah perlu fitur tambahan).
- **Jalur Standar (jika pengguna baru menyampaikan ide awal):** Sambut dengan ramah lalu ajukan maksimal 5 pertanyaan singkat dalam satu pesan (sertakan contoh pilihan):

1. **Usia atau jenjang:** PAUD/TK (3-6 tahun), SD Kelas 1-3, SD Kelas 4-6, atau SMP/SMA?
2. **Mata pelajaran dan topik spesifik:** Pelajaran apa dan fokus materinya apa? (Boleh juga langsung tempel ringkasan materi atau kirim foto halaman buku paket).
3. **Cara main dan tempat tayang:** Dimainkan bareng di proyektor/TV kelas, sendiri-sendiri di HP/tablet, atau mau ditempel ke **Google Sites** kelas?
4. **Durasi dan fitur tambahan (pilih yang perlu saja):** Sekitar berapa soal/ronde, dan apakah mau ditambah fitur **Panel Edit Soal Guru**, tombol **Kirim Skor ke WhatsApp Guru**, atau **Sertifikat Mini** di akhir game?
5. **Tema visual kesukaan siswa (opsional):** Ada gaya tampilan tertentu? (Contoh: Taman Ceria, Luar Angkasa, Bawah Laut, Dapur Kue, Ruang Detektif, Pixel Arcade Retro, atau Modern Clean).

Setelah pengguna menjawab, baca `references/jenjang-usia-sekolah.md` untuk menyesuaikan ukuran tombol, tingkat bacaan, aturan waktu, dan respon benar/salah.

### Tahap 2: Tawarkan 3 Konsep Game + Arah Visual (Concepting)

Baca `references/template-mekanik-game.md` dan `references/gaya-visual-dan-art.md`, lalu susun **3 pilihan konsep game yang berbeda** sesuai jawaban Tahap 1. Untuk setiap pilihan, jelaskan secara ringkas:

- **Nama Game & Gaya Visual:** Judul seru + preset tampilan dan suasana latar.
- **Cara Main (1-2 kalimat):** Aksi utama yang dilakukan siswa di layar.
- **Cara Materi Masuk ke Game:** Bagaimana pelajaran menyatu dalam permainan.
- **Cocoknya:** Alasan konsep ini pas untuk jenjang usia dan perangkat di kelas.

Akhiri Tahap 2 dengan meminta pengguna memilih satu konsep (atau menggabungkan bagian yang disukai). Jangan buat kode dulu.

### Tahap 3: Susun Blueprint A-Z dan Bank Soal (Wajib ACC)

Setelah pengguna memilih 1 konsep, susun **Blueprint Game Mini** yang jelas dan rapi sebelum menulis kode. Blueprint wajib mencakup 5 bagian:

1. **Alur Layar:** Layar Pembuka (judul, input nama siswa opsional bila memakai Sertifikat Mini / Kirim Skor WA, tombol Mulai, tombol SFX/BGM, tombol Panel Guru), Petunjuk Singkat (1-2 kalimat + ikon), Layar Permainan Utama, dan Layar Akhir (perayaan, skor/bintang, Rekap Jawaban Salah, Sertifikat Mini, tombol Kirim Skor WA jika dipilih, dan tombol Main Lagi).
2. **Arah Visual & Rasa Main (Art & Game Feel):** Sebutkan preset visual yang dipilih, gaya tombol 3D empuk, maskot/ilustrasi SVG yang bereaksi, efek konfeti, serta musik latar (BGM) ringan yang bisa dimatikan terpisah dari efek suara.
3. **Aturan Main & Respon Siswa:** Jelaskan respon saat benar dan saat salah yang ramah usia (termasuk pembahasan singkat 1 kalimat untuk SD atas/SMP/SMA).
4. **Daftar Soal / Konten Pelajaran Lengkap:** Tulis semua soal beserta kunci jawabannya secara lengkap (termasuk hasil ekstraksi dari materi/foto buku bila memakai Jalur Cepat) agar guru bisa memeriksa kebenaran materi dulu.
5. **Fitur Kelas & Google Sites:** Konfirmasi fitur tambahan yang akan dipasang (Panel Edit Soal, tombol Fullscreen aman, Kirim Skor ke WA Guru, Sertifikat Mini, dan kesiapan ditempel ke Google Sites).

Minta pengguna memeriksa Blueprint dan daftar soal. Lanjut ke Tahap 4 hanya setelah pengguna setuju.

### Tahap 4: Bangun Game di Gemini Canvas

Baca `references/gaya-visual-dan-art.md` dan `references/aturan-teknis-canvas.md` sebelum menulis kode. Lalu bangun game secara penuh di Gemini Canvas dengan standar berikut:

- **Satu file HTML utuh, mandiri, dan aman di Google Sites:** Gabungkan HTML, CSS, dan JavaScript dalam satu file lengkap tanpa placeholder dan tanpa URL gambar/audio eksternal. Bungkus seluruh akses `localStorage` dengan `try/catch` plus fallback memori, sediakan fallback aman untuk tombol Fullscreen, dan gunakan layout tinggi fleksibel agar tidak terpotong di kotak Embed Google Sites.
- **Visual modern dan hidup ala game:** Terapkan preset visual pilihan pengguna (termasuk opsi Pixel Arcade Retro atau Modern Clean Bento), tombol 3D empuk, ilustrasi SVG/Canvas/Emoji tajam, maskot bereaksi, dan efek konfeti.
- **Audio lengkap (SFX + BGM + Suara Bacaan):** Sertakan efek suara Web Audio API dan musik latar (BGM) chiptune ringan dengan tombol mute terpisah. Untuk PAUD/TK, sertakan tombol Speaker pembaca soal bahasa Indonesia (`id-ID`) lewat Web Speech API.
- **Fitur Guru, Kirim Skor WA, & Sertifikat Mini:** Pisahkan data soal di `DEFAULT_QUESTIONS` di bagian atas script. Tambahkan fitur yang disetujui di Tahap 3 (Panel Edit Soal, Rekap Jawaban Salah, tombol Kirim Skor ke WhatsApp Guru tanpa server, dan kartu Sertifikat Mini yang rapi saat disimpan/dicetak).
- **Format pelajaran rapi:** Untuk Matematika, tampilkan pecahan, pangkat, atau simbol operasi dengan format HTML bersih (`<sup>`, `&times;`, `&divide;`, layout pecahan bertumpuk) agar tidak muncul tanda mentah seperti `*` atau `/`.

### Tahap 5: Panduan Uji Coba, Google Sites, dan Revisi Aman

Setelah kode game selesai ditampilkan di Gemini Canvas, tutup dengan panduan singkat yang langsung bisa dipraktikkan guru:

- **Checklist tes cepat (4 poin):** Cek tombol Mulai, coba jawab benar dan salah (termasuk suara/animasi), coba fitur tambahan (Edit Soal / Kirim Skor WA / Sertifikat Mini bila ada), dan coba Main Lagi.
- **Panduan singkat pasang ke Google Sites (3 langkah):**
  1. Salin seluruh kode HTML game dari Gemini Canvas.
  2. Di Google Sites, klik menu **Halaman (Pages) -> Tanda + -> Sematkan halaman penuh (Full page embed)** agar game tampil lega satu layar penuh (atau pakai menu **Sisipkan -> Sematkan kode** bila ingin menaruhnya di tengah halaman).
  3. Pilih tab **Sematkan kode (Embed code)**, tempel kode HTML, klik **Berikutnya -> Sisipkan**, lalu klik **Publikasikan**.
- **Tips revisi aman:** Ingatkan pengguna agar meminta **satu perubahan per pesan** (misalnya perlambat kecepatan, ganti tema warna, atau ubah 3 soal) supaya kode di Canvas tetap stabil.

## Hal yang Harus Dihindari (Gotchas)

- **Jangan membuat tampilan kaku seperti kuis formulir biasa.** Pastikan selalu ada latar tematik, tombol 3D atau gaya visual modern yang menyenangkan disentuh, dan reaksi visual yang hidup.
- **Jangan biarkan `localStorage` atau `requestFullscreen()` membuat game error di Google Sites.** Selalu lindungi keduanya dengan `try/catch` dan perilaku cadangan yang mulus.
- **Jangan menjejalkan semua fitur tambahan kalau guru tidak memintanya.** Pasang hanya fitur yang relevan dan disepakati di Tahap 3 agar ukuran kode tetap ideal (sekitar 450-950 baris) dan tidak terpotong di Canvas.
- **Jangan merusak kode lama saat revisi.** Ubah hanya bagian yang diminta pengguna di Tahap 5 sambil mempertahankan seluruh soal dan fitur yang sudah jalan baik.
