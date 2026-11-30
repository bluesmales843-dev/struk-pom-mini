# Struk Pom Mini — v1.13 (2026-11-30)

Pencarian printer tidak lagi diam tanpa kabar bila daftar tidak muncul.

## Yang baru

- **Batas waktu pencarian 30 detik**: bila daftar printer tidak kunjung muncul (misalnya jendela pilihan tidak terbuka, atau printer tidak ditemukan), setelah 30 detik aplikasi berhenti menunggu dan memberi tahu apa yang harus diperiksa: printer menyala, Bluetooth HP aktif, dan printer tidak terhubung ke HP lain. Sebelumnya status tetap "Mencari printer..." tanpa batas waktu.
- **Catatan tentang printer Bluetooth biasa**: catatan di bawah tombol Cari printer kini menjelaskan bahwa printer Bluetooth biasa (bukan BLE) tidak muncul di daftar ini — cetak tetap bisa lewat RawBT.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron, tema, plat nomor, pencarian printer v1.12) tetap sama.
- Bila printer dipilih dalam 30 detik, pencarian berjalan seperti biasa.
- Aplikasi kasir (kasir.html) mendapat batas waktu yang sama pada v1.6.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): pencarian yang tidak kunjung muncul menampilkan pesan timeout yang jelas; semua uji printer sebelumnya (layanan cetak dikenal, enumerasi penuh, gagal tersambung) tetap lolos. Uji dashboard, tab, tema, dan kasir tetap lolos.
