# Struk Pom Mini — v1.15 (2026-11-30)

Aplikasi kini memberi tahu bila penyebabnya ada di HP itu sendiri (izin atau browser).

## Yang baru

- **Pemeriksaan izin Bluetooth sebelum mencari**: bila izin Bluetooth ditolak di HP itu, aplikasi langsung memberi tahu: "Izin Bluetooth ditolak di HP ini. Aktifkan 'Perangkat di sekitar' untuk Chrome di Pengaturan HP." — bukan lagi daftar kosong tanpa penjelasan.
- **Pesan bila browser tidak mendukung Bluetooth langsung**: bila aplikasi dibuka di browser yang tidak mendukung Bluetooth (bukan Chrome), status memberi tahu: "Browser ini tidak mendukung Bluetooth langsung. Buka aplikasi lewat Chrome di HP ini."

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron, tema, plat nomor, pencarian printer v1.12–v1.14) tetap sama.
- Bila izin diberikan dan browser mendukung, pencarian berjalan seperti biasa.
- Aplikasi kasir (kasir.html) mendapat pemeriksaan yang sama pada v1.8.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): izin ditolak menampilkan pesan Pengaturan HP; browser tanpa Bluetooth menampilkan pesan Chrome; semua uji printer sebelumnya tetap lolos. Uji dashboard, tab, tema, dan kasir tetap lolos.
