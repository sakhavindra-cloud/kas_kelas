# KasOrg - Buku Kas Organisasi

Aplikasi sederhana untuk mengelola kas organisasi / kelas / komunitas.

## Fitur

- **Beranda**: Saldo kas real-time, ringkasan sudah/belum bayar, aksi cepat
- **Anggota**: Daftar nama + status Sudah Bayar / Belum Bayar (bisa di-tap)
- **Transaksi**: Catat pemasukan & pengeluaran dengan kategori
- **Laporan**: Ringkasan keuangan + daftar yang belum bayar
- Data tersimpan di browser (localStorage) → tetap aman meski offline
- Bisa diinstal sebagai aplikasi di HP Android/iOS (PWA)

## Cara Pakai di HP (Recommended)

### Cara 1: Langsung pakai sebagai Web App
1. Buka file `index.html` di browser Chrome / Edge / Samsung Internet
2. Atau upload folder ini ke hosting gratis (Netlify, Vercel, GitHub Pages, dll)
3. Di browser HP → menu **Install app** / **Add to Home screen**
4. Aplikasi akan muncul seperti APK biasa di layar utama

### Cara 2: Buat APK asli (gratis)
1. Buka https://www.pwabuilder.com
2. Masukkan URL aplikasi kamu (setelah di-hosting)
3. Klik **Package for stores** → pilih Android
4. Download APK yang dihasilkan

### Cara 3: Hosting cepat gratis
- Upload ke https://app.netlify.com/drop (seret folder kas-org)
- Atau pakai GitHub Pages

## Cara Ganti Nama Organisasi & Nominal Iuran
Klik ikon ⚙️ di pojok kanan atas → isi Nama Organisasi, Periode, dan Nominal Iuran.

## Catatan
- Data hanya tersimpan di HP/browser kamu. Backup lewat tombol Export di menu Laporan.
- Saat menandai anggota "Sudah Bayar", otomatis tercatat sebagai pemasukan iuran.
