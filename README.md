# Solar Metric by BSB Group

Kalkulator perencanaan PLTS (panel surya, inverter, baterai) dengan import Excel.
Satu paket untuk **Android (APK)**, **Windows (.exe)** dan **iPhone (Web App)**.

| Folder | Isi |
|---|---|
| `web/` | Web App (PWA) - bisa dipasang di iPhone & Android, jalan offline |
| `app/` + file Gradle | Proyek aplikasi Android (APK) |
| `.github/workflows/` | Otomatis build APK + publikasi web app |

---

## Unduh APK Android
Setiap perubahan di cabang `main` otomatis membuat APK baru (±5 menit) di halaman **Releases**:
- Rilis terbaru: `https://github.com/<username>/solar-metric/releases/latest`
- Link langsung APK: `https://github.com/<username>/solar-metric/releases/latest/download/SolarMetric-BSB.apk`

Saat memasang APK di HP, izinkan "Instal dari sumber tidak dikenal".
Untuk iPhone, gunakan versi web (lihat Cara 2).

Untuk mengubah tampilan/rumus, edit `web/index.html` lalu commit ke `main`.

## Link aplikasi (web) – Android, Windows, iPhone
Setiap update di cabang `main` juga otomatis menerbitkan web app ke:
`https://csumantri05-del.github.io/solar-metric/`

- **Android**: buka di Chrome → tombol **Pasang di HP** (atau **Unduh APK**).
- **Windows**: buka di Chrome/Edge → tombol **Pasang di komputer** (atau ikon pasang di address bar).
- **iPhone**: buka di Safari → Bagikan → **Tambahkan ke Layar Utama**.

Aktifkan sekali: **Settings → Pages → Source: GitHub Actions**.

### Link Netlify (tanpa nama akun di alamat)
Repo ini punya `netlify.toml` yang menerbitkan folder `web/`. Hubungkan proyek Netlify ke repo ini
(Project configuration → Build & deploy → Link repository), maka setiap update di `main` otomatis tayang.

## Aplikasi Windows
Setiap build juga membuat aplikasi Windows 10/11 di halaman **Releases**:
- Installer: `https://github.com/<username>/solar-metric/releases/latest/download/SolarMetric-BSB-Setup.exe`
- Portable (tanpa instal): `https://github.com/<username>/solar-metric/releases/latest/download/SolarMetric-BSB-Portable.exe`

Jika Windows menampilkan "Windows protected your PC", klik **More info** → **Run anyway**
(muncul karena aplikasi belum memakai sertifikat code signing berbayar).
Kode aplikasi desktop ada di folder `desktop/` (Electron) dan memakai `web/index.html` yang sama.

## CARA 2: Hanya web app, tanpa akun GitHub (Netlify Drop)
1. Buka https://app.netlify.com/drop
2. Seret folder `web` ke halaman itu → dapat link `https://xxxx.netlify.app`.
3. Pasang di HP seperti langkah di atas. (Cara ini tidak membuat file APK.)

## CARA 3: Build APK sendiri dengan Android Studio
File → Open → pilih folder ini → Build → Build APK(s).

---

## Tentang App Store (iPhone)
iPhone tidak bisa memasang file APK. Agar muncul di App Store diperlukan akun
Apple Developer (USD 99/tahun) dan Mac dengan Xcode. Setelah web app online,
paket iOS dapat dibuat dari link tersebut lewat https://www.pwabuilder.com.
Untuk penggunaan internal tim/klien, Web App (Tambahkan ke Layar Utama) sudah cukup.

## Fitur
- Perhitungan panel, inverter, baterai (rumus Solar Metric V7)
- Analisis biaya & BEP: tarif PLN per golongan, investasi, hemat per bulan, ROI, grafik arus kas 25 tahun
- Waktu pakai per perangkat: siang, malam, 24 jam atau jam sendiri; baterai bisa diukur sesuai pemakaian malam
- Rincian material instalasi (deskripsi, jumlah, satuan, harga) + jasa instalasi, tampil sebagai RAB di laporan
- Hitung beban dari tagihan PLN bulanan (tanpa daftar perangkat)
- Penghematan sesuai Permen ESDM No. 2/2024: hanya listrik surya yang terpakai sendiri yang dihitung; ukuran panel otomatis
- Harga jual: margin keuntungan, PPN, keuntungan BSB (internal); BEP dihitung dari harga ke klien
- Surat penawaran klien siap cetak (nomor, rincian harga jual, PPN, terbilang, termin, garansi, masa berlaku)
- Simpan banyak proyek di perangkat
- Jenis sistem On-Grid / Hybrid / Off-Grid (100% PLTS): hari otonomi, cadangan panel, MPPT, kecukupan energi tahun 1 & 25, biaya listrik per kWh, pembanding genset opsional
- Tampilan dasbor: lima tab (Hitung, Harga, Teknis, 25 Tahun, Penawaran), kartu buka-tutup dengan ringkasan, tabel arus kas per tahun
- Import Excel (.xlsx/.csv) + template Excel (`web/Template_SolarMetric_BSB.xlsx`)
- Cetak / simpan PDF laporan, bagikan ringkasan
- Data tersimpan otomatis, berjalan offline
