# Stock Opname - SCANDIA Botani

Aplikasi stock opname gratis untuk toko cabang. Berjalan sebagai PWA (bisa dipasang di HP), dengan data di **Google Sheets**, API di **Google Apps Script**, dan foto bukti di **Google Drive**. Tanpa server berbayar.

## Fitur

- Hitung barang dagang dan aset toko dalam satu aplikasi.
- Scan barcode dengan kamera (mode Normal dan Ketat), baca barcode dari foto, atau ketik manual.
- Cari berdasarkan nama. Produk atau aset baru bisa ditambah langsung.
- Foto bukti dari kamera atau galeri, lengkap dengan time stamp (tanggal, jam, lokasi) yang bisa diatur.
- Jumlah dan kondisi barang (Good, Broken, Waste, Lainnya).
- Riwayat hitungan bisa diubah (jumlah, lokasi, foto) atau dihapus. Semua perubahan tercatat.
- Beberapa sesi opname. Admin bisa menyelesaikan, membuka kembali, atau menghapus sesi.
- Dashboard, tab Hasil (filter, pencarian, urut selisih), dan galeri foto per barang.
- Cek Stok dari sheet `Stok_Toko`.
- Unduh hasil ke Excel (.xlsx): hasil scan saja, semua, atau tabel akurasi per kategori. Beberapa sesi bisa digabung menjadi satu file.
- Akun Admin dan User, daftar lokasi yang bisa diedit, dua bahasa (ID/EN), tema terang dan gelap mengikuti pengaturan HP.

## Struktur

| File | Fungsi |
|---|---|
| `index.html` | Seluruh tampilan dan logika aplikasi (satu file) |
| `sw.js` | Service worker (cache dan mode offline untuk tampilan) |
| `manifest.webmanifest` | Pengaturan PWA |
| `icon.svg`, `logo.svg`, `logo-mark.svg` | Ikon dan logo |
| `Code.gs` | Kode Google Apps Script (API). Ditempel di editor Apps Script, tidak ikut di-host |

## Sheet yang dipakai

Dibuat otomatis bila belum ada, kecuali yang diisi sendiri.

| Sheet | Isi |
|---|---|
| `Master_Produk` | Daftar barang (diisi sendiri). Kolom F dipakai sebagai nama kategori di tabel akurasi |
| `Stok_Toko` | Stok sistem toko. Kolom: Barcode, Nama_Barang, Stok_Sistem (diisi sendiri) |
| `Produk_Baru` | Produk baru yang ditambah petugas |
| `Sesi` | Daftar sesi opname |
| `Hitungan` | Setiap entri hitungan barang |
| `Hasil_Sesi` | Salinan hasil akhir saat sesi diselesaikan |
| `Master_Aset` | Daftar aset toko (diisi sendiri) |
| `Aset_Baru`, `Hitungan_Aset`, `Hasil_Aset` | Padanan sheet di atas untuk aset |
| `Pengguna`, `Petugas` | Akun dan nama petugas |
| `Daftar_Lokasi` | Pilihan lokasi (diatur dari menu Pengaturan) |

## Cara memasang

### 1. Google Sheets dan Apps Script

1. Buat spreadsheet baru, lalu isi `Master_Produk`, `Stok_Toko`, dan (untuk aset) `Master_Aset`.
2. Buka **Extensions → Apps Script**, tempel isi `Code.gs`.
3. Di bagian atas `Code.gs`, isi `KODE_AKSES` (kode rahasia untuk mendaftar akun).
4. Untuk fitur aset, jalankan fungsi `siapkanAset` satu kali (setujui izin akses yang diminta).
5. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
6. Salin URL web app (berakhiran `/exec`).

Setiap kali `Code.gs` diubah, buat versi baru: **Deploy → Manage deployments → Edit → New version**.

### 2. Aplikasi web (GitHub Pages)

1. Di `index.html`, ganti nilai `API_URL` dengan URL web app dari langkah 1.
2. Unggah `index.html`, `sw.js`, `manifest.webmanifest`, dan file ikon ke repositori.
3. Aktifkan **Settings → Pages** (branch `main`, folder root).
4. Buka alamat GitHub Pages di HP, lalu pilih **Tambahkan ke layar utama** agar terpasang seperti aplikasi.

### 3. Pemakaian pertama

1. Buka aplikasi, pilih **Daftar**, isi kode akses. Akun pertama otomatis menjadi **Admin**.
2. Di tab **Sesi**, pilih jenis sesi (Barang dagang atau Aset toko), lalu buat sesi.
3. Di tab **Hitung**, scan atau cari barang, isi jumlah dan foto, lalu simpan.
4. Di tab **Hasil** dan **Dashboard**, lihat selisih dan unduh hasilnya.
5. Setelah selesai, Admin menekan **Selesaikan sesi**.

## Pembaruan

1. Ganti `Code.gs` di Apps Script dan buat **New version**.
2. Ganti `index.html` dan `sw.js` di GitHub. Naikkan nomor versi di `sw.js` (`VERSI`) setiap kali ada perubahan supaya cache HP ikut diperbarui.
3. Buka aplikasi dua kali di HP.

## Catatan

- Foto disimpan di folder Google Drive pemilik skrip. Nama folder: `CYCLE COUNT - SCANDIA Botani - Foto`, dengan subfolder `Aset`. Jangan ganti namanya, karena skrip akan membuat folder baru.
- Data dilindungi akun (username dan password). `KODE_AKSES` hanya dipakai saat mendaftar.
- Kamera dan pembaca barcode butuh HTTPS. GitHub Pages sudah memakai HTTPS.
- Pembaca barcode memakai `BarcodeDetector` bawaan browser (Chrome Android). Bila tidak tersedia, dipakai pustaka cadangan `html5-qrcode` (dimuat dari CDN jsDelivr).
