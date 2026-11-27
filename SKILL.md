---
name: build-games-on-gemini-canvas
description: Merancang dan membangun game edukasi interaktif untuk anak PAUD, TK, dan SD yang siap dimainkan di Gemini Canvas dari A sampai Z. Gunakan skill ini setiap kali pengguna ingin membuat game anak sekolah, game edukasi, permainan kelas, media belajar interaktif, kuis seru, atau meminta bantuan merancang konsep, alur, dan kode game di Gemini Canvas.
---
# Build Games on Gemini Canvas

Panduan terstruktur dari A sampai Z untuk membantu guru, orang tua, atau pemula merancang dan membangun game edukasi anak PAUD, TK, dan SD di Gemini Canvas agar hasilnya rapi, seru, sesuai usia, dan langsung bisa dimainkan tanpa error.

## Kapan Skill Ini Digunakan

- Pengguna ingin membuat game edukasi untuk anak PAUD, TK, atau SD (Kelas 1 sampai 6).
- Pengguna ingin membuat media belajar interaktif atau permainan kelas memakai fitur Gemini Canvas.
- Pengguna masih bingung menentukan konsep, mekanik, alur, atau tampilan game anak sebelum mulai membuat kodenya.
- Pengguna ingin memperbaiki game Canvas yang sebelumnya gagal, berantakan, atau tidak sesuai harapan.

## Prinsip Utama

1. **Jangan langsung membuat kode di awal.** Kesalahan terbesar saat membuat game di Gemini Canvas adalah langsung menulis kode dari permintaan singkat. Selalu ajak pengguna melewati Tahap 1 sampai Tahap 3 terlebih dahulu agar konsep dan isi soal benar-benar matang, kecuali pengguna sudah menyertakan blueprint lengkap beserta daftar soalnya dan meminta langsung dibuatkan kode.
2. **Gunakan bahasa sederhana tanpa istilah teknis.** Anggap pengguna adalah guru atau pemula non-coding. Hindari istilah seperti "state management", "DOM", "hit-box", atau "FPS" saat berdiskusi dengan pengguna.
3. **Satu tahap selesai, baru lanjut.** Di akhir Tahap 1, Tahap 2, dan Tahap 3, selalu berhenti dan minta konfirmasi pengguna sebelum melangkah ke tahap berikutnya.
4. **Materi belajar menyatu dengan permainan.** Hindari membuat kuis pilihan ganda yang membosankan. Jadikan materi pelajaran sebagai bagian dari aksi bermain (menangkap, memilah, mencocokkan, menyusun, atau berpetualang).
5. **100% mandiri di Gemini Canvas.** Kode game harus berupa satu file HTML mandiri (HTML + CSS + JavaScript) tanpa ketergantungan gambar atau file audio dari URL luar agar tidak pernah pecah atau gagal muat.

## Alur Kerja A sampai Z (5 Tahap)

### Tahap 1: Gali Ide dan Target (Discovery)

Saat pengguna baru menyampaikan ide awal, sambut dengan ramah lalu ajukan maksimal 5 pertanyaan singkat dan mudah dijawab dalam satu pesan. Berikan contoh pilihan di setiap pertanyaan agar pengguna tidak bingung:

1. **Usia atau jenjang anak:** PAUD/TK (3-6 tahun), SD Kelas Awal (Kelas 1-3), atau SD Kelas Atas (Kelas 4-6)?
2. **Materi atau topik pelajaran:** Pelajaran apa dan topik spesifiknya apa? (Contoh: mengenal warna, penjumlahan 1-20, rantai makanan, kosakata bahasa Inggris).
3. **Cara main di kelas:** Dimainkan bareng-bareng di layar proyektor/TV kelas (dipandu guru), atau dimainkan sendiri-sendiri di HP/tablet/laptop?
4. **Durasi dan jumlah tantangan:** Kira-kira mau berapa lama (misalnya 3-5 menit untuk pemanasan, atau 10 menit untuk latihan) dan sekitar berapa soal?
5. **Tema kesukaan anak (opsional):** Ada tema tertentu yang disukai anak-anak? (Contoh: luar angkasa, kebun binatang, bawah laut, dapur kue, petualangan hutan).

Setelah pengguna menjawab, baca `references/jenjang-paud-tk-sd.md` untuk menyesuaikan aturan desain, ukuran tombol, tingkat bacaan, dan kesulitan sesuai jenjang yang dipilih.

### Tahap 2: Tawarkan 3 Konsep Game (Concepting)

Baca `references/template-mekanik-game.md`, lalu susun **3 pilihan konsep game yang berbeda** sesuai jawaban pengguna di Tahap 1. Untuk setiap pilihan, jelaskan dengan ringkas:

- **Nama Game & Tema:** Judul menarik dan suasana visualnya.
- **Cara Main (1-2 kalimat):** Apa yang dilakukan anak di layar.
- **Cara Materi Masuk ke Game:** Bagaimana soal/materi pelajaran menyatu dalam permainan.
- **Cocoknya:** Kenapa konsep ini pas untuk jenjang dan alat yang dipakai di kelas.

Akhiri Tahap 2 dengan meminta pengguna memilih salah satu konsep (atau menggabungkan bagian yang disukai). Jangan buat kode dulu.

### Tahap 3: Susun Blueprint A-Z dan Bank Soal (Wajib ACC)

Setelah pengguna memilih 1 konsep, susun **Blueprint Game Mini** yang jelas dan rapi sebelum masuk ke pembuatan kode. Blueprint wajib mencakup 5 bagian berikut:

1. **Alur Layar:**
   - Layar Pembuka (Judul besar, tombol "Mulai Main", tombol suara ON/OFF, dan pilihan tingkat kesulitan jika perlu).
   - Petunjuk Singkat (maksimal 1-2 kalimat sangat jelas + ikon visual).
   - Layar Permainan Utama (area main, skor/bintang, progres soal seperti "Soal 3 dari 10").
   - Layar Akhir (perayaan ramah anak, jumlah bintang/skor, dan tombol "Main Lagi").
2. **Aturan Main & Respon Anak:** Jelaskan apa yang terjadi saat anak menjawab benar (animasi senang, suara ceria, poin/bintang) dan saat salah (respon lembut dan menyemangati, boleh coba lagi, tidak menghukum berlebihan).
3. **Daftar Soal / Konten Pelajaran Lengkap:** Tulis semua soal dan kunci jawabannya secara transparan agar guru bisa memeriksa kebenaran materi sebelum jadi game.
4. **Rencana Tampilan & Suara:** Palet warna cerah yang nyaman di mata, karakter/ikon yang digambar lewat kode (SVG/Canvas/Emoji), dan efek suara bawaan browser.
5. **Mode Kontrol Guru (jika dipakai di proyektor):** Misalnya tombol jeda, tombol lanjut soal manual, atau tombol ulang cepat.

Minta pengguna memeriksa Blueprint dan daftar soal tersebut. Tanyakan apakah sudah cocok atau ada soal/aturan yang ingin diubah. Lanjut ke Tahap 4 hanya setelah pengguna setuju.

### Tahap 4: Bangun Game di Gemini Canvas

Baca `references/aturan-teknis-canvas.md` sebelum menulis kode. Lalu bangun game secara penuh di Gemini Canvas dengan mematuhi semua standar berikut:

- **Satu file HTML lengkap dan rapi:** Gabungkan HTML, CSS, dan JavaScript dalam satu file utuh tanpa memotong bagian kode atau meninggalkan komentar placeholder seperti `// tambahkan soal lainnya di sini`.
- **Visual tanpa file eksternal:** Gunakan ilustrasi SVG inline, HTML5 Canvas, CSS art, atau emoji yang tajam. Dilarang menaruh URL gambar eksternal (`https://...png/jpg`) yang rawan pecah.
- **Efek suara bawaan (Web Audio API):** Buat efek suara ceria (klik, benar, salah lembut, menang) memakai Web Audio API yang baru aktif setelah interaksi klik pertama pengguna, lengkap dengan tombol Mute/Unmute.
- **Ramah jenjang PAUD/TK/SD:** Gunakan font bulat yang mudah dibaca, tombol besar (minimal 56px-72px), kontras warna jelas, dan layout responsif yang tetap proporsional di proyektor 16:9 maupun layar HP/tablet tanpa scroll yang mengganggu.
- **Kode modular dan aman direvisi:** Pisahkan data soal dalam satu array `QUESTIONS` yang jelas di bagian atas script agar mudah ditambah atau diganti nanti.
- **Antisipasi bug umum:** Pastikan timer/interval dibersihkan saat restart, tombol tidak bisa diklik ganda saat transisi soal, dan semua teks di layar berbahasa Indonesia yang hangat untuk anak.

### Tahap 5: Panduan Uji Coba dan Revisi Aman

Setelah kode game selesai ditampilkan di Gemini Canvas, tutup dengan panduan singkat yang praktis bagi pengguna:

- **Checklist tes cepat (4 poin):** Cek tombol Mulai, coba jawab benar dan salah, cek tombol suara, dan coba tombol Main Lagi sampai selesai.
- **Tips revisi aman:** Ingatkan pengguna bahwa jika ingin mengubah sesuatu (misalnya memperlambat kecepatan, mengubah warna, atau mengganti daftar soal), cukup minta **satu perubahan per pesan** agar kode game di Canvas tetap stabil dan tidak rusak.

## Hal yang Harus Dihindari (Gotchas)

- **Jangan menjejalkan terlalu banyak fitur di versi pertama.** Game yang fokus pada satu mekanik utama yang mulus jauh lebih berhasil di kelas daripada game rumit yang penuh bug.
- **Jangan memakai teks panjang untuk PAUD/TK.** Untuk anak yang belum lancar membaca, utamakan gambar/ikon besar, warna, bentuk, angka besar, dan fitur suara pembaca teks (Web Speech API bahasa Indonesia sebagai pelengkap jika didukung browser).
- **Jangan memberi efek "Game Over" yang bikin anak sedih.** Untuk anak PAUD, TK, dan SD awal, gunakan sistem bintang, semangat mencoba lagi, dan petunjuk visual alih-alih hukuman kalah yang keras.
- **Jangan merusak kode lama saat revisi.** Saat pengguna meminta revisi kecil di Tahap 5, pertahankan seluruh struktur dan daftar soal yang sudah berjalan baik, ubah hanya bagian yang diminta.
