# Panduan Gaya Visual, Art, dan Rasa Main (Game Feel v3)

Gunakan panduan ini di Tahap 2 sampai Tahap 4 agar hasil game di Gemini Canvas terlihat modern, hidup, dan menarik sesuai usia siswa, bukan seperti formulir web yang datar.

## 1. 7 Preset Palet Warna & Gaya Visual Siap Pakai

Pilih satu preset yang paling sesuai dengan tema pilihan pengguna dan usia siswa:

1. **Taman Ceria (PAUD/TK & SD Awal):**
   - Latar langit gradasi `#87CEEB` ke `#E0F7FA`, bukit rumput `#7BC96F`, kartu soal `#FFFFFF`, teks `#1E293B`.
   - Tombol ceria: Merah `#FF595E`, Kuning `#FFCA3A`, Hijau `#8AC926`, Biru `#1982C4`, Ungu `#6A4C93`.

2. **Petualangan Luar Angkasa (SD 1-6):**
   - Latar angkasa `#0F172A` ke `#1E1B4B` dengan titik bintang SVG, kartu soal `#FFFFFF` dengan border `#38BDF8`, aksen emas `#FACC15`.
   - Tombol kontras tinggi: Oranye `#F97316`, Hijau `#22C55E`, Ungu `#A855F7`, Merah muda `#EC4899`.

3. **Bawah Laut Segar (PAUD/TK & SD):**
   - Latar laut gradasi `#0284C7` ke `#0E7490` dengan gelembung naik pelan, dasar pasir `#FDE68A`, kartu soal `#FFFFFF`, teks `#0F172A`.
   - Aksen koral `#FB7185`, kuning ikan `#FBBF24`, hijau rumput laut `#34D399`.

4. **Dapur Kue & Pasar Seru (PAUD/TK & SD Awal):**
   - Latar krem hangat `#FFF7ED` ke `#FFEDD5`, papan kayu `#B45309`, kartu soal `#FFFFFF`, aksen stroberi `#F43F5E`, cokelat `#78350F`, mint `#10B981`.

5. **Ruang Detektif / Laboratorium (SD Atas & SMP/SMA):**
   - Latar gelap elegan `#111827` atau slate terang `#F8FAFC`, kartu `#1F2937` / `#FFFFFF`, aksen biru elektrik `#3B82F6`, zamrud `#10B981`, amber `#F59E0B`.

6. **Pixel Arcade Retro (Favorit SD Atas & SMP):**
   - Latar ungu-biru arcade `#1A103C` dengan pola grid tipis, border tegas `4px solid #000000` dengan bayangan kotak keras (`box-shadow: 4px 4px 0 #000000`, `border-radius: 6px`), font monospace tebal (`'Courier New', monospace` atau rounded pixel-feel).
   - Warna neon ramah mata: Kuning koin `#FDE047`, Hijau 1-UP `#4ADE80`, Cyan `#22D3EE`, Merah hati `#FB7185`.

7. **Modern Clean / Bento UI (Estetik untuk SMP & SMA/SMK):**
   - Latar abu-biru lembut `#F1F5F9` dengan kartu putih bersih `#FFFFFF` bergaya bento (`border: 1px solid #E2E8F0`, `border-radius: 20px`, bayangan lembut `0 8px 24px rgba(15,23,42,0.06)`).
   - Aksen profesional modern: Indigo `#4F46E5`, Teal `#0D9488`, Coral `#F43F5E`, teks utama `#0F172A`, teks sekunder `#475569`.

## 2. Standar Tombol 3D Empuk (Tactile Game Buttons)

Untuk tema anak dan arcade, jangan gunakan tombol datar standar browser. Berikan kesan tombol empuk yang terasa tertekan saat diklik atau disentuh:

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

Untuk preset **Modern Clean / Bento UI** (SMP/SMA), gunakan tombol pill/card bersih dengan border halus, efek hover naik ringan (`translateY(-2px)`), dan warna status hijau/merah yang jelas saat dipilih.

## 3. Ilustrasi, Maskot, & Sertifikat Mini

- **Latar tematik berlapis:** Tambahkan minimal 2 elemen dekorasi SVG atau CSS yang bergerak sangat pelan (awan mengambang, bintang berkedip, gelembung naik, atau grid halus) agar layar terasa hidup tanpa mengganggu konsentrasi membaca soal.
- **Maskot yang bereaksi:** Sediakan satu karakter dari SVG inline atau Emoji besar di dekat area soal yang ekspresinya berubah saat diam, saat benar (melompat/senang), dan saat salah (menyemangati).
- **Desain Sertifikat Mini (jika dipilih di Tahap 3):** Tampilkan kartu sertifikat berbingkai emas/tema di layar akhir berisi judul "Sertifikat Juara", nama siswa, judul game, bintang/skor yang diraih, tanggal hari ini otomatis, dan tombol **Simpan / Cetak Sertifikat** (`window.print()` dengan `@media print` yang hanya mencetak kartu sertifikat secara bersih).
- **Kejelasan visual (Color-blind safe):** Selain membedakan tombol dengan warna, selalu sertakan huruf/angka (A, B, C, D) atau ikon bentuk yang jelas di setiap tombol.

## 4. Rasa Main (Game Feel / Juice)

- **Jawaban Benar:** Tombol memantul (`scale(1.06)`), muncul teks melayang `+10` atau bintang emas, serta semburan 15-25 partikel konfeti warna-warni ringan.
- **Jawaban Salah:** Tombol bergetar halus ke kiri-kanan (`@keyframes shake` selama 0.35 detik), tanpa suara bising yang mengagetkan.
- **Progres Visual yang Jelas:** Tampilkan bilah progres (progress bar) atau titik pos di bagian atas agar siswa selalu tahu seberapa dekat mereka dengan garis finis.
- **Tipografi Ramah Baca:** Gunakan tumpukan font bulat yang bersih (`'Fredoka', 'Nunito', 'Quicksand', 'Comic Neue', system-ui, sans-serif`) untuk PAUD/TK/SD, atau sans-serif modern (`'Plus Jakarta Sans', 'Inter', system-ui, sans-serif`) untuk preset Modern Clean SMP/SMA.
