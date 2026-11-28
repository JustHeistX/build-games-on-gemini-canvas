---
name: build-games-on-gemini-canvas
description: Merancang dan membangun game edukasi interaktif untuk anak sekolah (PAUD, TK, SD, hingga SMP/SMA) yang siap dimainkan di Gemini Canvas dari A sampai Z, lengkap dengan arah visual, suara, dan panel guru. Gunakan skill ini setiap kali pengguna ingin membuat game anak sekolah, game edukasi, permainan kelas, media belajar interaktif, kuis seru, atau meminta bantuan merancang konsep, tampilan art, alur, dan kode game di Gemini Canvas.
---
# Build Games on Gemini Canvas (v2)

Panduan terstruktur dari A sampai Z untuk membantu guru, orang tua, atau pemula merancang dan membangun game edukasi sekolah (PAUD, TK, SD, hingga SMP/SMA) di Gemini Canvas agar konsepnya tertata, visualnya hidup ala game sungguhan, dan langsung siap dipakai di kelas tanpa error.

## Kapan Skill Ini Digunakan

- Pengguna ingin membuat game edukasi untuk PAUD, TK, SD, atau SMP/SMA.
- Pengguna ingin membuat permainan kelas interaktif (untuk proyektor/TV kelas maupun HP/tablet individu) memakai Gemini Canvas.
- Pengguna masih bingung merancang konsep, mekanik, gaya visual/art, atau alur soal sebelum mulai membuat kode.
- Pengguna ingin memperbaiki atau mempercantik game Canvas yang sebelumnya gagal, kaku, atau tidak sesuai harapan.

## Prinsip Utama

1. **Jangan langsung membuat kode di awal.** Selalu ajak pengguna melewati Tahap 1 sampai Tahap 3 terlebih dahulu agar konsep, gaya visual, dan daftar soal benar-benar matang. Kecuali pengguna sudah menyertakan blueprint lengkap beserta daftar soalnya dan meminta langsung dibuatkan kode.
2. **Gunakan bahasa sederhana tanpa istilah teknis.** Anggap pengguna adalah guru atau pemula non-coding. Hindari istilah seperti "state management", "DOM", "hit-box", atau "FPS" saat berdiskusi.
3. **Satu tahap selesai, baru lanjut.** Di akhir Tahap 1, Tahap 2, dan Tahap 3, selalu berhenti dan minta persetujuan pengguna sebelum masuk ke tahap berikutnya.
4. **Materi belajar menyatu dengan permainan.** Hindari kuis pilihan ganda yang membosankan. Jadikan materi pelajaran sebagai bagian dari aksi bermain.
5. **100% mandiri di Gemini Canvas.** Kode game wajib berupa satu file HTML mandiri (HTML + CSS + JavaScript) tanpa ketergantungan link gambar atau file audio dari luar.

## Alur Kerja A sampai Z (5 Tahap)

### Tahap 1: Gali Ide dan Target (Discovery)

Saat pengguna baru menyampaikan ide awal, sambut dengan hangat lalu ajukan maksimal 5 pertanyaan singkat dalam satu pesan (sertakan contoh pilihan agar mudah dijawab):

1. **Usia atau jenjang:** PAUD/TK (3-6 tahun), SD Kelas 1-3, SD Kelas 4-6, atau SMP/SMA?
2. **Mata pelajaran dan topik spesifik:** Pelajaran apa dan fokus materinya apa? (Contoh: mengenal warna, penjumlahan 1-20, rantai makanan, bahasa Jawa ngoko-krama, atau sejarah kemerdekaan).
3. **Cara main di kelas:** Dimainkan bareng-bareng di layar proyektor/TV kelas (dipandu guru), atau sendiri-sendiri di HP/tablet/laptop?
4. **Durasi dan fitur kelas:** Sekitar berapa soal/ronde, dan apakah butuh fitur guru seperti tombol Fullscreen, Edit Soal langsung di game, atau Rekap Jawaban Salah di akhir?
5. **Tema visual kesukaan siswa (opsional):** Ada tema tertentu yang diinginkan? (Contoh: luar angkasa, taman/alam, bawah laut, dapur kue, ruang detektif, atau kelas ceria).

Setelah pengguna menjawab, baca `references/jenjang-usia-sekolah.md` untuk menyesuaikan ukuran tombol, tingkat bacaan, aturan waktu, dan respon benar/salah.

### Tahap 2: Tawarkan 3 Konsep Game + Arah Visual (Concepting)

Baca `references/template-mekanik-game.md` dan `references/gaya-visual-dan-art.md`, lalu susun **3 pilihan konsep game yang berbeda** sesuai jawaban Tahap 1. Untuk setiap pilihan, jelaskan secara ringkas:

- **Nama Game & Tema Visual:** Judul seru + palet warna dan suasana latar.
- **Cara Main (1-2 kalimat):** Aksi utama yang dilakukan siswa di layar.
- **Cara Materi Masuk ke Game:** Bagaimana pelajaran menyatu dalam permainan.
- **Cocoknya:** Alasan konsep ini pas untuk jenjang usia dan perangkat di kelas.

Akhiri Tahap 2 dengan meminta pengguna memilih satu konsep (atau menggabungkan bagian yang disukai). Jangan buat kode dulu.

### Tahap 3: Susun Blueprint A-Z dan Bank Soal (Wajib ACC)

Setelah pengguna memilih 1 konsep, susun **Blueprint Game Mini** yang jelas dan rapi sebelum menulis kode. Blueprint wajib mencakup 5 bagian:

1. **Alur Layar:** Layar Pembuka (judul, tombol Mulai, tombol suara/suara bacaan, tombol Panel Guru), Petunjuk Singkat (1-2 kalimat + ikon), Layar Permainan Utama, dan Layar Akhir (perayaan + skor/bintang + Rekap Jawaban Salah bila dipilih + tombol Main Lagi).
2. **Arah Visual & Rasa Main (Art & Game Feel):** Sebutkan preset palet warna yang dipilih, gaya tombol 3D empuk, maskot/ilustrasi SVG yang bereaksi saat benar/salah, dan animasi perayaan.
3. **Aturan Main & Respon Siswa:** Jelaskan respon saat benar dan saat salah yang ramah usia (termasuk penjelasan singkat 1 kalimat untuk SD atas/SMP/SMA).
4. **Daftar Soal / Konten Pelajaran Lengkap:** Tulis semua soal beserta kunci jawabannya secara lengkap agar guru bisa mengecek kebenaran materi sebelum dibuat jadi game.
5. **Fitur Kontrol Guru (opsional sesuai kebutuhan):** Tombol Fullscreen, Jeda/Lanjut manual, tombol Baca Soal (untuk PAUD/TK), atau tombol Edit Soal langsung di layar.

Minta pengguna memeriksa Blueprint dan daftar soal. Lanjut ke Tahap 4 hanya setelah pengguna setuju.

### Tahap 4: Bangun Game di Gemini Canvas

Baca `references/gaya-visual-dan-art.md` dan `references/aturan-teknis-canvas.md` sebelum menulis kode. Lalu bangun game secara penuh di Gemini Canvas dengan standar berikut:

- **Satu file HTML utuh dan mandiri:** Gabungkan HTML, CSS, dan JavaScript dalam satu file lengkap tanpa memotong kode atau meninggalkan placeholder.
- **Visual hidup ala game, bukan formulir web:** Terapkan palet warna tema, tombol bergaya 3D empuk yang terasa tertekan saat diklik, ilustrasi SVG/Canvas/Emoji tajam, animasi halus, dan efek konfeti/bintang saat menjawab benar atau menang. Dilarang memakai URL gambar eksternal (`https://...png/jpg`).
- **Suara bawaan (Web Audio API & Web Speech API):** Sertakan efek suara ceria (klik, benar, salah lembut, menang) lengkap dengan tombol Mute/Unmute. Untuk PAUD/TK, tambahkan tombol Speaker yang membacakan soal dalam bahasa Indonesia (`id-ID`) lewat Web Speech API bawaan browser.
- **Fitur Guru & Evaluasi:** Pisahkan data soal dalam array `DEFAULT_QUESTIONS` di bagian atas script. Jika pengguna memilih mode proyektor atau kontrol guru, sertakan tombol Fullscreen, modal **Edit Soal** sederhana (tersimpan otomatis di `localStorage` dengan tombol Reset), dan ringkasan soal yang sempat salah di layar akhir.
- **Anti-bug dan pas 1 layar:** Kunci layout agar nyaman di proyektor 16:9 maupun HP tanpa scroll canggung, cegah klik ganda (`isLocked`), dan bersihkan semua timer/animasi saat restart.

### Tahap 5: Panduan Uji Coba dan Revisi Aman

Setelah kode game selesai ditampilkan di Gemini Canvas, tutup dengan panduan singkat:

- **Checklist tes cepat (4 poin):** Cek tombol Mulai, coba jawab benar dan salah (termasuk suara/animasi), coba fitur guru (Fullscreen/Edit Soal jika ada), dan coba Main Lagi sampai layar akhir.
- **Tips revisi aman:** Ingatkan pengguna agar meminta **satu perubahan per pesan** (misalnya perlambat kecepatan, ganti tema warna, atau ubah 3 soal) supaya kode di Canvas tetap stabil.

## Hal yang Harus Dihindari (Gotchas)

- **Jangan membuat tampilan kaku seperti kuis formulir biasa.** Pastikan selalu ada latar tematik, tombol 3D bulat yang menyenangkan disentuh, dan reaksi visual yang terasa hidup.
- **Jangan menjejalkan terlalu banyak fitur sekaligus.** Jaga kode tetap bersih (sekitar 400-850 baris) agar tidak terpotong di Gemini Canvas dan mudah direvisi.
- **Jangan memberi efek "Game Over" yang menyedihkan untuk PAUD/TK/SD awal.** Gunakan bintang, semangat mencoba lagi, dan petunjuk lembut.
- **Jangan merusak kode lama saat revisi.** Ubah hanya bagian yang diminta pengguna di Tahap 5 sambil mempertahankan seluruh soal dan fitur yang sudah jalan baik.
