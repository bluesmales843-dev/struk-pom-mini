# Struk Pom Mini — v1.12 (2026-11-30)

Pencarian printer Bluetooth dibuat lebih cepat dan pesannya lebih jelas.

## Yang baru

- **Pencarian jalur cetak lebih cepat**: saat tersambung ke printer, aplikasi kini langsung mencoba layanan cetak yang dikenal (0xFF00, 0xFFE0, 0xFFF0, dan lainnya) sebelum memeriksa semua layanan satu per satu. Sebelumnya aplikasi selalu memeriksa semua layanan, sehingga tersambung bisa terasa lama dan kadang salah memilih jalur.
- **Status yang lebih jelas saat mencari**: saat "🔍 Cari printer" ditekan, status menjelaskan bahwa printer harus dipilih dari daftar yang muncul; saat tersambung, status berubah menjadi "Menyambung ke [nama printer]..." lalu "Terhubung: [nama printer]".
- **Petunjuk bila gagal tersambung**: bila printer tidak bisa disambung (misalnya printer masih terhubung ke HP lain — printer Bluetooth hanya bisa terhubung ke satu HP dalam satu waktu), status memberi tahu: "Gagal tersambung. Pastikan printer menyala dan tidak terhubung ke HP lain, lalu coba lagi."

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron, tema, plat nomor) tetap sama.
- Daftar layanan printer yang didukung tetap sama; bila printer tidak memakai layanan yang dikenal, aplikasi tetap memeriksa semua layanan seperti sebelumnya.
- Aplikasi kasir (kasir.html) mendapat perbaikan yang sama pada v1.5.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js, baru): layanan cetak dikenal dipakai langsung tanpa enumerasi penuh; bila tidak ada layanan dikenal, aplikasi jatuh ke enumerasi penuh; bila tidak ada jalur tulis, galatnya jelas; alur tombol Cari printer sampai "Terhubung: XPrinter XP-58"; dan kegagalan sambung memberi pesan yang mengarah ke HP lain. Uji dashboard, tab, tema, dan kasir tetap lolos.
