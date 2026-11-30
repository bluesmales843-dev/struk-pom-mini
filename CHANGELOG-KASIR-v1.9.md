# Kasir Pom Mini — v1.9 (2026-11-30)

RawBT kini ditawarkan pada setiap kegagalan cetak langsung, termasuk bila daftar printer dibatalkan (sama seperti aplikasi pemilik v1.16).

## Yang baru

- **RawBT ditawarkan pada semua kegagalan cetak langsung**: bila daftar printer dibatalkan atau pencarian kehabisan waktu, aplikasi kini tetap menawarkan "Coba lewat aplikasi RawBT?". Penting untuk printer Bluetooth biasa (SPP) seperti RPP02, yang memang tidak pernah muncul di daftar "Cari printer".

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema, plat nomor) tetap sama.
- Aplikasi pemilik (index.html) mendapat perubahan yang sama pada v1.16.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-kasir.js, kasus baru): printer tidak dipilih -> RawBT tetap ditawarkan dan transaksi selesai sebagai "Struk dikirim ke RawBT". Semua uji printer, dashboard, tab, tema, dan kasir tetap lolos.
