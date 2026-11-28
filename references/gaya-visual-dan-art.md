# Panduan Gaya Visual, Art, dan Rasa Main (Game Feel)

Gunakan panduan ini di Tahap 2 sampai Tahap 4 agar hasil game di Gemini Canvas terlihat seperti game edukasi sungguhan yang hidup dan menarik, bukan seperti formulir web yang datar.

## 1. 5 Preset Palet Warna & Tema Siap Pakai

Pilih satu preset yang paling sesuai dengan tema pilihan pengguna dan usia siswa:

1. **Taman Ceria (Cocok untuk PAUD/TK & SD Awal):**
   - Latar langit gradasi: `#87CEEB` ke `#E0F7FA`, bukit rumput `#7BC96F`, kartu soal putih `#FFFFFF`, teks gelap `#1E293B`.
   - Warna tombol ceria: Merah `#FF595E`, Kuning `#FFCA3A`, Hijau `#8AC926`, Biru `#1982C4`, Ungu `#6A4C93`.

2. **Petualangan Luar Angkasa (Cocok untuk SD 1-6):**
   - Latar angkasa: `#0F172A` ke `#1E1B4B` dengan titik bintang SVG, kartu soal `#FFFFFF` dengan border `#38BDF8`, aksen emas `#FACC15`.
   - Warna tombol kontras tinggi: Oranye `#F97316`, Hijau `#22C55E`, Ungu `#A855F7`, Merah muda `#EC4899`.

3. **Bawah Laut Segar (Cocok untuk PAUD/TK & SD):**
   - Latar laut gradasi: `#0284C7` ke `#0E7490` dengan gelembung naik pelan, dasar pasir `#FDE68A`, kartu soal `#FFFFFF`, teks `#0F172A`.
   - Aksen koral `#FB7185`, kuning ikan `#FBBF24`, hijau rumput laut `#34D399`.

4. **Dapur Kue & Pasar Seru (Cocok untuk PAUD/TK & SD Awal):**
   - Latar krem hangat `#FFF7ED` ke `#FFEDD5`, papan kayu `#B45309`, kartu soal `#FFFFFF`, aksen stroberi `#F43F5E`, cokelat `#78350F`, mint `#10B981`.

5. **Ruang Detektif / Laboratorium Modern (Cocok untuk SD Atas & SMP/SMA):**
   - Latar slate bersih `#F8FAFC` atau gelap elegan `#111827`, kartu `#FFFFFF` / `#1F2937`, aksen biru elektrik `#3B82F6`, zamrud `#10B981`, amber `#F59E0B`.

## 2. Standar Tombol 3D Empuk (Tactile Game Buttons)

Jangan gunakan tombol datar standar browser. Berikan kesan tombol empuk yang terasa "tertekan" saat diklik atau disentuh:

```css
.game-btn {
  border: 3px solid rgba(0, 0, 0, 0.15);
  border-radius: 20px;
  box-shadow: 0 6px 0 rgba(0, 0, 0, 0.22);
  font-weight: 800;
  cursor: pointer;
  transition: transform 0.1s ease, box-shadow 0.1s ease;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}
.game-btn:hover {
  filter: brightness(1.05);
}
.game-btn:active {
  transform: translateY(4px);
  box-shadow: 0 2px 0 rgba(0, 0, 0, 0.22);
}
```

## 3. Ilustrasi & Maskot Hidup Tanpa Gambar Eksternal

- **Latar tematik berlapis:** Tambahkan minimal 2 elemen dekorasi SVG atau CSS yang bergerak sangat pelan (misalnya awan mengambang, bintang berkedip, atau gelembung naik) agar layar terasa hidup namun tidak mengganggu konsentrasi membaca soal.
- **Maskot yang bereaksi:** Sediakan satu karakter sederhana dari SVG inline atau Emoji besar di dekat area soal yang ekspresinya berubah: tersenyum saat diam, melompat gembira saat jawaban benar, dan memberi gestur menyemangati saat salah.
- **Kejelasan visual (Color-blind safe):** Selain membedakan tombol dengan warna, selalu sertakan huruf/angka (A, B, C, D) atau ikon bentuk yang jelas di setiap tombol.

## 4. Rasa Main (Game Feel / Juice)

- **Jawaban Benar:** Tombol memantul (`scale(1.06)`), muncul teks melayang `+10` atau bintang emas, serta semburan 15-25 partikel konfeti warna-warni ringan.
- **Jawaban Salah:** Tombol bergetar halus ke kiri-kanan (`@keyframes shake` selama 0.35 detik), tanpa suara bising yang mengagetkan.
- **Progres Visual yang Jelas:** Tampilkan bilah progres (progress bar) atau titik pos di bagian atas agar siswa selalu tahu seberapa dekat mereka dengan garis finis.
- **Tipografi Ramah Baca:** Gunakan tumpukan font bulat yang bersih (`'Fredoka', 'Nunito', 'Quicksand', 'Comic Neue', system-ui, sans-serif`) dengan spasi antar huruf lega dan kontras teks tinggi.
