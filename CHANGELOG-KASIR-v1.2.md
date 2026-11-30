# Kasir Pom Mini — v1.2 (2026-11-30)

Aplikasi kasir otomatis mengikuti tema yang dipilih pemilik.

## Yang baru

- **Tema mengikuti pemilik**: kasir tidak punya pemilih tema sendiri. Tema yang dipilih pemilik di aplikasi pemilik (Biru, Hijau, Ungu, Oranye) tersinkron ke HP kasir lewat Supabase, dan aplikasi kasir memakai tema itu — kepala halaman, tombol utama dan sekunder, tombol mode (Isi per Rupiah / Isi per Liter), tautan, cincin fokus, dan gambar struk yang dibagikan.
- **Berubah langsung saat sinkron masuk**: bila pemilik mengganti tema selagi aplikasi kasir terbuka, tema kasir ikut berubah pada sinkron berikutnya (paling lama ~30 detik, atau segera lewat "Sinkron sekarang") tanpa perlu menutup aplikasi.
- **Tetap Biru bila belum ada tema**: bila pemilik belum pernah memilih tema, kasir memakai Biru seperti sebelumnya.

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron) tetap sama.
- Tidak ada pemilih tema di aplikasi kasir; tema hanya bisa diubah dari aplikasi pemilik.
- Aplikasi pemilik (index.html) tidak berubah pada versi ini.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-kasir.js): tema Hijau dari pemilik -> kasir hijau; tanpa tema -> Biru; ganti tema -> tersimpan. Uji jual/cetak dan uji login kasir tetap lolos, begitu juga seluruh uji aplikasi pemilik.
