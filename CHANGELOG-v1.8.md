# Struk Pom Mini — v1.8 (2026-11-30)

Kartu hero dashboard dibuat lebih besar dan menarik.

## Yang baru

- **Hero lebih besar**: padding lebih lega dan angka uang masuk diperbesar dari 34px menjadi 42px.
- **Watermark mesin pom**: logo ⛽ besar dan samar di sisi kanan hero, di belakang tulisan.
- **Kilau bergerak**: seberkas cahaya tipis menyapu hero perlahan setiap beberapa detik.
- **Cahaya (glow) lebih kuat**: lingkaran cahaya biru dan ungu diperbesar dan lebih terang.
- **Rata-rata per transaksi**: di bawah jumlah transaksi kini tertulis rata-rata nilai tiap transaksi hari ini, misal "2 transaksi • 2,31 L terjual • rata-rata Rp15.000" (tidak muncul bila belum ada transaksi).

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Kartu KPI, grafik, peringatan stok, dan tab bawah tetap seperti sebelumnya.
- Aplikasi kasir (kasir.html) tidak berubah.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: watermark dan kilau ada, rata-rata per transaksi benar (Rp33.333 pada data uji), dan tanpa transaksi tidak ada teks rata-rata. Uji tab dan uji kasir tetap lolos.
