# Kasir Pom Mini — v1.6 (2026-11-30)

Pencarian printer tidak lagi diam tanpa kabar bila daftar tidak muncul (sama seperti aplikasi pemilik v1.13).

## Yang baru

- **Batas waktu pencarian 30 detik**: bila daftar printer tidak kunjung muncul, setelah 30 detik aplikasi berhenti menunggu dan memberi tahu apa yang harus diperiksa: printer menyala, Bluetooth HP aktif, dan printer tidak terhubung ke HP lain. Printer Bluetooth biasa (bukan BLE) tidak muncul di daftar ini.

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema, plat nomor) tetap sama.
- Aplikasi pemilik (index.html) mendapat batas waktu yang sama pada v1.13.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): pencarian yang tidak kunjung muncul menampilkan pesan timeout yang jelas; semua uji printer sebelumnya tetap lolos. Uji jual/cetak, login kasir, tema, dan plat tetap lolos.
