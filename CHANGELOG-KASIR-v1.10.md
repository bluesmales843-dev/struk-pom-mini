# Kasir Pom Mini — v1.10 (2026-11-30)

Kasir mengikuti mode "Selalu cetak lewat RawBT" dari pemilik (sama seperti aplikasi pemilik v1.17).

## Yang baru

- **Mengikuti pengatur RawBT pemilik**: bila pemilik mencentang "Selalu cetak lewat RawBT" di Pengaturan, setiap "Bayar dan cetak" di kasir langsung mengirim struk ke aplikasi RawBT — tanpa membuka daftar "Cari printer". Pengatur tersinkron dari pemilik, jadi kasir tidak perlu mengatur sendiri.
- Pesan selesai menyesuaikan: "Struk dikirim ke RawBT" bila struk dikirim lewat RawBT.

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema, plat nomor) tetap sama.
- Bila pengatur tidak dicentang pemilik, cetak berjalan seperti biasa.
- Aplikasi pemilik (index.html) mendapat pengatur ini pada v1.17.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): mode RawBT aktif -> kirim langsung lewat RawBT; mode mati -> gagal seperti biasa. Semua uji printer, dashboard, tab, tema, dan kasir tetap lolos.
