# Aturan Teknis Khusus Gemini Canvas (v2: Anti-Error, Suara, & Panel Guru)

Patuhi standar teknis ini saat menulis kode di Tahap 4 agar game langsung jalan mulus di pratinjau Gemini Canvas, aman untuk proyektor maupun HP, dan praktis dipakai guru di kelas.

## 1. Struktur Satu File Mandiri (Single-File HTML5)

- Tulis seluruh kode dalam **satu file HTML lengkap** (`<!DOCTYPE html> ... </html>`) dengan CSS di `<style>` dan JavaScript di `<script>`.
- **Dilarang keras** menggunakan link gambar eksternal (`https://...jpg/png`) atau file audio eksternal (`https://...mp3`). Semua visual wajib dibuat mandiri dengan SVG inline, HTML5 Canvas, CSS shapes, atau emoji.
- Kunci tampilan utama agar pas di 1 layar tanpa scroll yang mengganggu (`min-height: 100dvh;` dan container fleksibel yang aman di proyektor 16:9 maupun layar HP).

## 2. Efek Suara Mandiri (Web Audio API) + Baca Soal Otomatis (Web Speech API)

Sediakan tombol Mute/Unmute (`soundEnabled`) di pojok atas, dan buat `AudioContext` baru setelah interaksi klik pertama agar tidak diblokir browser:

```javascript
let audioCtx = null;
let soundEnabled = true;

function playTone(freq, duration, type = 'sine', delay = 0) {
  if (!soundEnabled) return;
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime + delay);
    gain.gain.setValueAtTime(0.12, audioCtx.currentTime + delay);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + delay + duration);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start(audioCtx.currentTime + delay);
    osc.stop(audioCtx.currentTime + delay + duration);
  } catch (e) {}
}

function sfxCorrect() { playTone(523.25, 0.12, 'triangle', 0); playTone(659.25, 0.12, 'triangle', 0.1); playTone(783.99, 0.25, 'triangle', 0.2); }
function sfxWrong()   { playTone(280, 0.18, 'sine', 0); playTone(220, 0.25, 'sine', 0.14); }
function sfxWin()     { [523, 659, 784, 1046].forEach((f, i) => playTone(f, 0.22, 'triangle', i * 0.11)); }

function speakIndo(text) {
  if (!soundEnabled || !('speechSynthesis' in window)) return;
  try {
    window.speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    u.lang = 'id-ID';
    u.rate = 0.92;
    window.speechSynthesis.speak(u);
  } catch (e) {}
}
```

Gunakan `speakIndo()` pada tombol Speaker khusus untuk PAUD/TK atau saat guru ingin soal dibacakan.

## 3. Panel Kontrol Guru (Opsional Sesuai Kebutuhan Kelas)

Saat game dipakai di kelas atau proyektor, tambahkan bar kontrol ringkas di pojok atas layar:

- **Tombol Fullscreen:** Memanggil `document.documentElement.requestFullscreen()` dengan fallback aman bila dibatasi iframe.
- **Tombol Edit Soal (Panel Guru):** Membuka modal sederhana di mana guru dapat melihat, mengubah teks soal/pilihan/jawaban benar, atau menambah soal baru dalam format daftar ramah baca tanpa menyentuh kode. Simpan hasil editan ke `localStorage` dengan kunci unik per game, dan sediakan tombol **Reset ke Soal Awal**.
- **Rekap Jawaban Salah di Layar Akhir:** Catat soal yang sempat dijawab salah ke array `missedQuestions`, lalu tampilkan ringkasannya di layar akhir (judul "Materi yang Perlu Diulang") agar guru langsung tahu bagian mana yang perlu dibahas ulang bersama siswa.

## 4. Kebersihan State & Ukuran Kode

- Pisahkan data soal di bagian paling atas `<script>` dalam variabel `const DEFAULT_QUESTIONS = [...]` dengan seluruh soal ditulis lengkap.
- **Cegah klik ganda:** Gunakan `let isLocked = false;` selama animasi feedback berlangsung (700-1000 ms).
- **Bersihkan semua timer/animasi saat restart:** Simpan ID `setInterval`, `setTimeout`, dan `requestAnimationFrame` lalu bersihkan setiap kali pindah layar atau mengulang game.
- **Jaga ukuran kode tetap ideal:** Targetkan kisaran **400 sampai 850 baris** yang bersih dan terstruktur agar tidak mudah terpotong di Gemini Canvas dan aman saat direvisi satu per satu.
