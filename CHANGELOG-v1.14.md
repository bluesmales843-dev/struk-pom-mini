# Struk Pom Mini — v1.14 (2026-11-30)

Dukungan untuk printer RPP02: mode pairing dan tes cetak lewat RawBT.

## Yang baru

- **Tombol "🖨️ Tes cetak via RawBT"** di bagian Printer Bluetooth (Pengaturan): mengirim struk tes pendek ("TES PRINTER", nama usaha, "Printer terhubung dengan baik.") ke aplikasi RawBT. Bila RawBT belum terpasang, tombol membuka halaman RawBT di Play Store. Berguna untuk memastikan printer bisa mencetak lewat RawBT tanpa harus melakukan penjualan dulu.
- **Petunjuk mode pairing RPP02**: catatan di bawah tombol Cari printer kini menjelaskan bahwa printer RPP02 harus dimasukkan ke mode pairing dulu — matikan printer, lalu tahan tombol power sampai lampu berkedip cepat — baru ketuk Cari printer. RPP02 memakai Bluetooth biasa (SPP), sehingga tanpa mode pairing ia tidak muncul di daftar.
- **Pesan timeout menyebut mode pairing**: bila pencarian 30 detik tidak menemukan printer, pesan kini menyarankan untuk mencoba mode pairing.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron, tema, plat nomor, pencarian printer v1.12–v1.13) tetap sama.
- Cetak langsung lewat Bluetooth tetap dicoba dulu saat "Bayar dan cetak"; bila gagal, aplikasi tetap menawarkan RawBT seperti sebelumnya.
- Aplikasi kasir (kasir.html) mendapat tombol tes dan pesan yang sama pada v1.7.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): tombol Tes cetak via RawBT membuka intent RawBT berisi teks tes pada kedua aplikasi; semua uji printer sebelumnya (layanan cetak dikenal, enumerasi penuh, timeout, gagal tersambung) tetap lolos. Uji dashboard, tab, tema, dan kasir tetap lolos.
