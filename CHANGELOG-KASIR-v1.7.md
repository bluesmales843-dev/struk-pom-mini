# Kasir Pom Mini — v1.7 (2026-11-30)

Dukungan untuk printer RPP02: tes cetak lewat RawBT dan petunjuk mode pairing (sama seperti aplikasi pemilik v1.14).

## Yang baru

- **Tombol "🖨️ Tes cetak via RawBT"** di bagian Printer Bluetooth (layar utama): mengirim struk tes pendek ke aplikasi RawBT. Bila RawBT belum terpasang, tombol membuka halaman RawBT di Play Store.
- **Pesan timeout menyebut mode pairing**: bila pencarian 30 detik tidak menemukan printer, pesan kini menyarankan mode pairing (tahan tombol power printer sampai lampu berkedip cepat).

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema, plat nomor) tetap sama.
- Aplikasi pemilik (index.html) mendapat tombol tes dan petunjuk yang sama pada v1.14.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): tombol Tes cetak via RawBT membuka intent RawBT berisi teks tes; semua uji printer sebelumnya tetap lolos. Uji jual/cetak, login kasir, tema, dan plat tetap lolos.
