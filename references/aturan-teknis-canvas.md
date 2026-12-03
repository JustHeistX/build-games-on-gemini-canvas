# Aturan Teknis Khusus Gemini Canvas & Google Sites (v3)

Patuhi standar teknis ini saat menulis kode di Tahap 4 agar game langsung jalan mulus di Gemini Canvas, aman ditempel di Google Sites, lengkap dengan audio, Panel Guru, Kirim Skor WA, dan Sertifikat Mini.

## 1. Struktur Satu File Mandiri & Aman di Google Sites (Iframe-Safe)

- Tulis seluruh kode dalam **satu file HTML lengkap** (`<!DOCTYPE html> ... </html>`) dengan CSS di `<style>` dan JavaScript di `<script>`.
- **Dilarang keras** menggunakan link gambar eksternal (`https://...jpg/png`) atau file audio eksternal (`https://...mp3`). Semua visual wajib dibuat mandiri dengan SVG inline, HTML5 Canvas, CSS shapes, atau emoji.
- **Tinggi layar fleksibel (Anti Terpotong di Google Sites):** Jangan mengunci `height: 100dvh; overflow: hidden;` secara kaku tanpa ruang aman. Gunakan `min-height: 100vh; width: 100%; overflow-x: hidden;` dengan container utama terpusat (`max-width: 960px; margin: 0 auto;`) agar tetap muat rapi di proyektor 16:9 sekaligus tidak memotong tombol bawah saat ditempel di kotak *Embed* Google Sites atau layar HP.
- **Pelindung `localStorage` (Wajib untuk Google Sites):** Google Sites menjalankan kode Embed di dalam *sandboxed iframe* yang sering memblokir `localStorage`. Selalu gunakan helper aman dengan cadangan memori sementara:

```javascript
const memoryStore = {};
function safeGet(key, fallback) {
  try {
    const val = window.localStorage.getItem(key);
    return val !== null ? JSON.parse(val) : fallback;
  } catch (e) {
    return key in memoryStore ? memoryStore[key] : fallback;
  }
}
function safeSet(key, value) {
  memoryStore[key] = value;
  try {
    window.localStorage.setItem(key, JSON.stringify(value));
  } catch (e) {}
}
```

- **Tombol Fullscreen Aman di Iframe:** Bungkus `requestFullscreen()` dalam `try/catch`. Jika dibatasi oleh iframe Google Sites, alihkan secara otomatis ke class CSS `.focus-mode` yang memperluas area game memenuhi seluruh kotak tampilan.

## 2. Audio Mandiri: SFX + BGM Chiptune Ringan + Suara Bacaan

Sediakan 2 tombol kontrol audio terpisah di pojok atas: **SFX** (`sfxEnabled`) dan **Musik/BGM** (`bgmEnabled`, default mati atau mulai pelan setelah klik tombol "Mulai Main" agar tidak mengganggu kelas):

```javascript
let audioCtx = null;
let sfxEnabled = true;
let bgmEnabled = false;
let bgmTimer = null;

function getAudioCtx() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  if (audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}

function playTone(freq, duration, type = 'sine', delay = 0, vol = 0.12) {
  if (!sfxEnabled) return;
  try {
    const ctx = getAudioCtx();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
    gain.gain.setValueAtTime(vol, ctx.currentTime + delay);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(ctx.currentTime + delay);
    osc.stop(ctx.currentTime + delay + duration);
  } catch (e) {}
}

function sfxCorrect() { playTone(523.25, 0.12, 'triangle', 0); playTone(659.25, 0.12, 'triangle', 0.1); playTone(783.99, 0.25, 'triangle', 0.2); }
function sfxWrong()   { playTone(280, 0.18, 'sine', 0); playTone(220, 0.25, 'sine', 0.14); }
function sfxWin()     { [523, 659, 784, 1046].forEach((f, i) => playTone(f, 0.22, 'triangle', i * 0.11)); }

function startBgm() {
  stopBgm();
  if (!bgmEnabled) return;
  const notes = [261.6, 329.6, 392.0, 329.6, 293.7, 349.2, 440.0, 392.0];
  let step = 0;
  bgmTimer = setInterval(() => {
    if (!bgmEnabled) return;
    try {
      const ctx = getAudioCtx();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(notes[step % notes.length], ctx.currentTime);
      gain.gain.setValueAtTime(0.03, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.24);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + 0.25);
      step++;
    } catch (e) {}
  }, 320);
}
function stopBgm() { if (bgmTimer) { clearInterval(bgmTimer); bgmTimer = null; } }

function speakIndo(text) {
  if (!sfxEnabled || !('speechSynthesis' in window)) return;
  try {
    window.speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    u.lang = 'id-ID';
    u.rate = 0.92;
    window.speechSynthesis.speak(u);
  } catch (e) {}
}
```

## 3. Kirim Skor ke WhatsApp Guru (Zero-Backend)

Jika fitur ini dipilih di Tahap 3, tampilkan kolom **Nama Siswa** di Layar Pembuka (atau Layar Akhir) dan tombol **Kirim Skor ke Guru (WhatsApp)** di Layar Akhir:

```javascript
function sendScoreToWhatsApp(studentName, gameTitle, score, total, missedList, teacherPhone = '') {
  const missedText = missedList.length
    ? `\nPerlu diulang:\n- ${missedList.join('\n- ')}`
    : '\nSemua soal dijawab benar!';
  const msg = `Halo Bu/Pak Guru!\nNama: ${studentName || 'Siswa'}\nGame: ${gameTitle}\nSkor: ${score}/${total}${missedText}`;
  const cleanPhone = teacherPhone.replace(/[^0-9]/g, '');
  const base = cleanPhone ? `https://wa.me/${cleanPhone}` : 'https://wa.me/';
  window.open(`${base}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener,noreferrer');
}
```

Catatan penting:
- Sediakan opsi di Panel Guru agar guru bisa mengisi nomor WA tujuan (format `628...`) secara opsional, atau biarkan kosong sehingga siswa tinggal memilih kontak gurunya di WhatsApp.
- Sertakan juga tombol **Salin Rekap Skor** (`navigator.clipboard.writeText` dengan fallback) jika siswa bermain di komputer yang tidak terpasang WhatsApp.

## 4. Sertifikat Mini & Format Pelajaran Rapi

- **Sertifikat Mini:** Jika dipilih di Tahap 3, tampilkan kartu sertifikat bergaya rapi di Layar Akhir dengan nama siswa, judul game, bintang/skor, tanggal otomatis, serta tombol **Cetak / Simpan PDF** (`window.print()`). Tambahkan aturan `@media print` agar saat dicetak hanya kartu sertifikat yang muncul di halaman.
- **Format Matematika Rapi:** Gunakan simbol HTML resmi (`&times;` untuk kali, `&divide;` untuk bagi, `<sup>2</sup>` untuk pangkat, serta elemen `<span class="frac"><span>3</span><span>4</span></span>` untuk pecahan bertumpuk) agar soal terlihat seperti buku pelajaran asli.

## 5. Panel Kontrol Guru, State Bersih, & Ukuran Kode

- **Panel Guru:** Tombol **Edit Soal** membuka modal ramah baca untuk menambah/mengubah soal (disimpan lewat `safeSet`) + tombol **Reset ke Soal Awal**, serta **Rekap Jawaban Salah** di layar akhir.
- **Data soal terpisah:** Letakkan seluruh soal secara lengkap di variabel `const DEFAULT_QUESTIONS = [...]` pada bagian paling atas `<script>`.
- **Anti-bug:** Gunakan `let isLocked = false;` untuk mencegah klik ganda saat animasi feedback, dan bersihkan semua timer/interval/BGM saat restart.
- **Ukuran kode ideal:** Jaga total kode tetap bersih di kisaran **450 sampai 950 baris** agar tidak terpotong di Gemini Canvas dan tetap mudah direvisi satu per satu.
