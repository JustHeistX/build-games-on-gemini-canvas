# Aturan Teknis Khusus Gemini Canvas (Anti-Error & Siap Main)

Patuhi standar teknis ini saat menulis kode di Tahap 4 agar game langsung jalan mulus di pratinjau Gemini Canvas, aman untuk proyektor maupun HP, dan mudah direvisi.

## 1. Struktur Satu File Mandiri (Single-File HTML5)

- Tulis seluruh kode dalam **satu file HTML lengkap** (`<!DOCTYPE html> ... </html>`) dengan CSS di dalam `<style>` dan JavaScript di dalam `<script>`.
- Hindari ketergantungan library eksternal berat atau build step yang tidak perlu. Jika menggunakan font, prioritaskan font sistem ramah anak yang langsung tersedia (`'Fredoka', 'Nunito', 'Comic Neue', 'Quicksand', system-ui, sans-serif`) agar tampilan tetap rapi meski tanpa internet.
- **Dilarang keras** menggunakan link gambar eksternal (`https://...jpg/png`) atau file audio eksternal (`https://...mp3`). Semua visual wajib dibuat mandiri dengan SVG inline, HTML5 Canvas, CSS shapes, atau emoji.

## 2. Tata Letak Responsif (1 Layar Penuh Tanpa Scroll)

- Kunci area utama game agar pas di layar (`height: 100dvh; overflow: hidden;` dengan container utama yang fleksibel dan aman pada rasio 16:9 proyektor maupun layar HP).
- Pastikan tidak ada tombol penting yang terpotong di bagian bawah layar pada resolusi laptop standar (1280x720 atau 1366x768).
- Berikan warna latar yang cerah namun lembut (hindari warna neon menyilaukan) serta kontras teks yang sangat terbaca dari jarak jauh.

## 3. Efek Suara Mandiri dengan Web Audio API

Gunakan synthesizer ringan berbasis Web Audio API sehingga game punya efek suara ceria tanpa file MP3. Selalu sediakan tombol Mute/Unmute (`soundEnabled`) di pojok layar, dan buat `AudioContext` baru setelah klik pertama pengguna agar tidak diblokir browser:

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
```

## 4. Kebersihan State & Antisipasi Bug Umum

- **Pisahkan data soal di bagian atas `<script>`** dalam variabel `const QUESTIONS = [...]` yang bersih dan jelas strukturnya. Tulis seluruh soal yang disepakati di Tahap 3 secara lengkap (jangan dipersingkat).
- **Cegah klik ganda (double-click bug):** Gunakan flag `let isLocked = false;` selama animasi feedback berlangsung (misalnya 700-1000 ms) agar anak tidak bisa menumpuk skor atau melewati dua soal sekaligus.
- **Bersihkan semua timer dan loop saat restart:** Simpan ID `setInterval`, `setTimeout`, atau `requestAnimationFrame` lalu bersihkan dengan `clearInterval` / `cancelAnimationFrame` setiap kali game diulang atau berpindah layar.
- **Feedback visual instan:** Tambahkan animasi ringan (misalnya efek memantul, konfeti sederhana di canvas/CSS, atau goyang lembut saat salah) supaya game terasa hidup seperti game sungguhan.

## 5. Menjaga Ukuran Kode Tetap Ringkas dan Stabil

- Usahakan total kode berada di kisaran **300 sampai 700 baris** yang bersih dan efisien. Hindari kode bertele-tele di atas 1.200 baris karena di Gemini Canvas kode yang terlalu panjang lebih rentan terpotong atau gagal diperbarui saat pengguna meminta revisi.
- Gunakan fungsi pembantu kecil (`renderQuestion()`, `handleAnswer()`, `showScreen(id)`, `resetGame()`) agar saat pengguna meminta revisi di Tahap 5, perubahan bisa dilakukan secara presisi tanpa merusak bagian lain.
