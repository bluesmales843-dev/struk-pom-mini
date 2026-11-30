# Struk Pom Mini — v1.16 (2026-11-30)

RawBT kini ditawarkan pada setiap kegagalan cetak langsung, termasuk bila daftar printer dibatalkan.

## Yang baru

- **RawBT ditawarkan pada semua kegagalan cetak langsung**: sebelumnya, bila daftar printer dibatalkan (tidak ada printer dipilih) atau pencarian kehabisan waktu, aplikasi tidak menawarkan RawBT. Sekarang tawaran "Coba lewat aplikasi RawBT?" muncul pada setiap kegagalan cetak langsung — termasuk saat daftar dibatalkan. Penting untuk printer Bluetooth biasa (SPP) seperti RPP02, yang memang tidak pernah muncul di daftar "Cari printer" (daftar itu hanya melihat printer BLE).
- Berlaku di tiga tempat: tombol "Bayar dan cetak" dan tombol cetak ulang dari tampilan struk.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, stok, pengeluaran, sinkron, tema, plat nomor, pencarian printer v1.12–v1.15, tombol Tes cetak via RawBT) tetap sama.
- Bila cetak langsung berhasil, tidak ada yang berubah.
- Aplikasi kasir (kasir.html) mendapat perubahan yang sama pada v1.9.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-kasir.js, kasus baru): printer tidak dipilih (daftar dibatalkan) -> RawBT tetap ditawarkan dan transaksi selesai sebagai "Struk dikirim ke RawBT". Semua uji printer, dashboard, tab, tema, dan kasir tetap lolos.
