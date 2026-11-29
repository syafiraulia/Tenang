# Tenang — mood journal

Aplikasi web kecil untuk **mencatat mood, gejala kesehatan mental, dan jurnal singkat** setiap hari, plus rekap kalender dan ringkasan untuk dibawa ke sesi konseling.

Dibuat sebagai satu file HTML tanpa server dan tanpa build. Tampilannya dirancang untuk iPhone (layar 375–430 px) dan iPad (portrait & landscape), dan bisa dipasang ke layar utama seperti aplikasi biasa.

## Fitur

- **Login sederhana**: layar sambutan + PIN untuk satu pengguna.
- **Beranda**: karakter mood hari ini, hari berturut-turut, pertanyaan jurnal harian, dan daftar entri terbaru dengan filter.
- **Check-in** (hari ini atau tanggal sebelumnya): 5 pilihan mood (Berat, Lesu, Biasa, Baik, Cerah), 6 slider gejala (cemas, sedih/hampa, mudah marah, sulit fokus, lelah, overthinking), jam tidur, tag, dan jurnal singkat (maks. 500 karakter).
- **Jurnal**: cari, filter per mood, baca/hapus entri (bisa diurungkan), tandai entri untuk dibahas di konseling.
- **Rekap mood**: kalender bulanan berwarna, ringkasan mood bulanan, grafik 14 hari, rata-rata gejala, dan hubungan tag dengan mood.
- **Profil**: jadwal konseling berikutnya, daftar diagnosa (status *Sementara*/*Final*), obat & terapi (bisa **scan foto** etiket/resep obat), ringkasan 14/30 hari yang bisa disalin untuk konselor.
- **Backup**: salin semua data sebagai teks, lalu pulihkan di perangkat lain.
- **Offline**: setelah dibuka sekali lewat HTTPS, aplikasi tetap bisa dibuka tanpa internet.

## Isi repo

| File | Fungsi |
| --- | --- |
| `index.html` | Seluruh aplikasi (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | Nama, warna, dan ikon saat dipasang ke layar utama |
| `sw.js` | Service worker untuk mode offline |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Ikon aplikasi |

## Menjalankan dengan GitHub Pages

1. Buat repository baru di GitHub (sebaiknya **Private**, lihat bagian Privasi).
2. Upload semua file di atas ke root repository (branch `main`).
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Aplikasinya ada di `https://<username>.github.io/<nama-repo>/`.

> GitHub Pages untuk repository private butuh akun GitHub berbayar. Dengan akun gratis, repository harus Public (kode terlihat publik, tapi **data jurnal tidak**, karena data tersimpan di perangkat masing-masing).

Untuk mencoba di komputer sendiri: buka `index.html` langsung di browser. Mode offline baru aktif saat dibuka lewat `https://`.

## Pasang di iPhone / iPad

1. Buka link GitHub Pages di **Safari**.
2. Ketuk tombol **Bagikan** → **Tambah ke Layar Utama**.
3. Aplikasi "Tenang" muncul sebagai ikon dan terbuka layar penuh.

## Mengganti nama pengguna & PIN

Di `index.html`, cari baris berikut lalu ubah nilainya:

```js
const USER='Fira',PIN='1919';
```

Teks "Fira" juga muncul di beberapa tempat di HTML (layar sambutan, layar PIN, profil). Cari `Fira` lalu ganti semuanya.

## Scan foto obat

Di tab Profil → **Scan foto**, pilih atau ambil foto resep / etiket kantong obat. Ada dua cara baca:

**1. Baca di perangkat (bawaan, gratis)**: memakai [Tesseract.js](https://github.com/naptha/tesseract.js). Foto tidak keluar dari HP. Bagus untuk **tulisan cetak** (etiket apotek, kemasan), termasuk format signa `½-0-½` (pagi-siang-malam) dan `S 2 dd 1`. Tulisan tangan dokter biasanya tidak terbaca. Butuh internet saat pertama dipakai.

**2. Baca dengan AI (opsional, untuk tulisan tangan)**: foto dikirim ke Claude (Anthropic) untuk dibaca.
1. Buat akun di [console.anthropic.com](https://console.anthropic.com), isi saldo, lalu buat **API key**.
2. Di Console, pasang **batas pengeluaran** supaya aman.
3. Di aplikasi: Profil → Obat & terapi → **Baca tulisan tangan dengan AI** → tempel kunci → **Simpan kunci**.
4. Setelah aktif, Scan foto otomatis memakai AI. Hasilnya diberi label keyakinan (tinggi/sedang/rendah) dan catatan bagian yang kurang terbaca.

Catatan:
- Kunci API hanya disimpan di browser perangkat itu (localStorage) dan **tidak ikut ke backup**. Jangan pakai fitur ini di perangkat yang dipakai bersama.
- Foto resep berisi data kesehatan. Aktifkan baca AI hanya kalau kamu nyaman foto dikirim ke Anthropic untuk diproses.
- Apa pun cara bacanya, hasilnya selalu draf yang bisa diubah. **Cocokkan dengan resep/etiket asli dan tanyakan apoteker kalau ragu**, terutama soal dosis.
- Scan foto tidak berfungsi di pratinjau Claude; jalankan dari GitHub Pages.

## Privasi & keamanan

- Semua data (entri, profil, diagnosa) disimpan di **localStorage browser di perangkat itu saja**. Tidak ada server, tidak ada akun, dan tidak ada yang dikirim ke internet.
- Data **tidak tersinkron** antarperangkat. Pakai **Salin backup** di tab Jurnal lalu **Pulihkan** di perangkat lain.
- Menghapus data situs/riwayat Safari atau mencopot aplikasi dari layar utama bisa menghapus data. Buat backup secara berkala.
- **PIN hanya kunci sederhana**, bukan enkripsi. PIN tertulis di kode, jadi siapa pun yang bisa membuka kode sumber bisa melihatnya. Fungsinya hanya mencegah orang yang meminjam perangkat langsung membaca jurnal.

## Catatan penting

Tenang adalah alat bantu mencatat, **bukan alat diagnosa atau pengganti tenaga profesional**. Diagnosa di tab Profil diisi sendiri oleh pengguna sesuai yang disampaikan psikolog/psikiater.

Jika kamu merasa tidak aman atau sedang dalam krisis, hubungi layanan darurat **112** atau layanan kesehatan jiwa Kemenkes di **119 ext 8**.

## Kredit

Karakter mood digambar orisinal sebagai SVG di dalam `index.html`. Huruf: Inter Tight, Newsreader, dan Archivo dari Google Fonts.
