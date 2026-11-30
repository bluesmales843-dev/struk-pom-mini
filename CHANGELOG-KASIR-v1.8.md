# Kasir Pom Mini — v1.8 (2026-11-30)

Aplikasi kini memberi tahu bila penyebabnya ada di HP itu sendiri (izin atau browser), sama seperti aplikasi pemilik v1.15.

## Yang baru

- **Pemeriksaan izin Bluetooth sebelum mencari**: bila izin Bluetooth ditolak di HP itu, aplikasi langsung memberi tahu untuk mengaktifkan "Perangkat di sekitar" untuk Chrome di Pengaturan HP.
- **Pesan bila browser tidak mendukung Bluetooth langsung**: status memberi tahu untuk membuka aplikasi lewat Chrome di HP itu.

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema, plat nomor) tetap sama.
- Aplikasi pemilik (index.html) mendapat pemeriksaan yang sama pada v1.15.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): izin ditolak menampilkan pesan Pengaturan HP; browser tanpa Bluetooth menampilkan pesan Chrome; semua uji printer sebelumnya tetap lolos. Uji jual/cetak, login kasir, tema, dan plat tetap lolos.
