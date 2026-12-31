# Kasir Kampus UMKM (Web + APK Android)

Aplikasi kasir (*Point of Sale*) ringan, 100% *offline*, dan responsif untuk toko kecil / UMKM sekitar kampus. Bisa dipakai langsung di **Laptop** (via browser) dan di **HP Android** (dalam bentuk file `.apk`).

## Fitur Utama
- **Pendataan Produk (CRUD):** Tambah, edit, hapus produk, harga modal, harga jual, kategori, dan indikator stok menipis.
- **Layar Kasir Cepat:** Pencarian barang, filter kategori, keranjang belanja, diskon, metode bayar **Tunai** (dengan tombol uang pas & pecahan cepat) dan **QRIS**, serta struk belanja siap salin ke WhatsApp atau cetak.
- **Rekapitulasi Penjualan:** Filter Hari Ini / Bulan Ini / Semua, total omzet, estimasi laba, rincian Tunai vs QRIS, 5 produk terlaris, riwayat transaksi (bisa batal & kembalikan stok), serta ekspor CSV.
- **Sinkronisasi HP <-> Laptop (Offline):** Backup & Restore data menggunakan format JSON di menu **Pengaturan**.

---

## Cara 1: Pakai Langsung di Laptop
1. Ekstrak file `.zip` ini.
2. Buka folder `www`, lalu klik dua kali file `index.html`.
3. Aplikasi langsung berjalan di browser (Chrome/Edge/Firefox) tanpa perlu internet.

---

## Cara 2: Ubah Menjadi File `.apk` Otomatis via GitHub Actions (Gratis, Tanpa Android Studio)
1. Buat akun gratis di [GitHub](https://github.com) lalu klik **New repository** (beri nama misalnya `kasir-kampus-umkm`, pilih **Public** atau **Private**, lalu klik **Create repository**).
2. Ekstrak file `.zip` ini di laptop/HP.
3. Unggah **seluruh isi folder** `kasir-kampus-umkm` ke repositori GitHub tersebut:
   - Pastikan struktur di GitHub berisi:
     - `package.json`
     - `capacitor.config.json`
     - `.gitignore`
     - `www/index.html`
     - `.github/workflows/build-apk.yml`
   - *Catatan:* Jika mengunggah lewat browser (Upload files) dan folder `.github` tersembunyi di perangkatmu, buat manual di GitHub dengan klik **Add file > Create new file**, ketik nama file `.github/workflows/build-apk.yml`, lalu salin isinya dari file `build-apk.yml` di paket ini.
4. Klik tab **Actions** di repositori GitHub.
5. Proses **Build APK Kasir Kampus UMKM** akan berjalan otomatis (atau klik **Run workflow** secara manual). Tunggu sekitar 3-5 menit hingga muncul centang hijau.
6. Klik hasil *workflow* yang sudah selesai, gulir ke bagian **Artifacts**, lalu klik **`Kasir-Kampus-UMKM-APK`** untuk mengunduh file `.zip` berisi `app-debug.apk`.

---

## Cara Instal `.apk` di HP Android
1. Ekstrak file `Kasir-Kampus-UMKM-APK.zip` yang diunduh dari GitHub untuk mendapatkan `app-debug.apk`.
2. Pindahkan `app-debug.apk` ke HP Android lalu ketuk untuk menginstal.
3. Jika muncul peringatan izin sumber tidak dikenal (*Unknown Sources*), aktifkan izin instalasi dari File Manager/Browser, lalu lanjutkan instalasi.
