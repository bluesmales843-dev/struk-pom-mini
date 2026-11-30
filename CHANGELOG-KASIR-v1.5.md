# Kasir Pom Mini — v1.5 (2026-11-30)

Pencarian printer Bluetooth dibuat lebih cepat dan pesannya lebih jelas (sama seperti aplikasi pemilik v1.12).

## Yang baru

- **Pencarian jalur cetak lebih cepat**: saat tersambung ke printer, aplikasi kini langsung mencoba layanan cetak yang dikenal (0xFF00, 0xFFE0, 0xFFF0, dan lainnya) sebelum memeriksa semua layanan satu per satu.
- **Status yang lebih jelas saat mencari**: saat "🔍 Cari printer" ditekan, status menjelaskan bahwa printer harus dipilih dari daftar yang muncul; saat tersambung, status berubah menjadi "Menyambung ke [nama printer]..." lalu "Terhubung: [nama printer]".
- **Petunjuk bila gagal tersambung**: bila printer tidak bisa disambung (misalnya printer masih terhubung ke HP lain), status memberi tahu: "Gagal tersambung. Pastikan printer menyala dan tidak terhubung ke HP lain, lalu coba lagi."

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema, plat nomor) tetap sama.
- Aplikasi pemilik (index.html) mendapat perbaikan yang sama pada v1.12.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): layanan cetak dikenal dipakai langsung tanpa enumerasi penuh; bila tidak ada layanan dikenal, aplikasi jatuh ke enumerasi penuh; bila tidak ada jalur tulis, galatnya jelas. Uji jual/cetak, login kasir, tema, dan plat tetap lolos.
