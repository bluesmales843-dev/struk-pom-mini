# Struk Pom Mini — v1.9 (2026-11-30)

Kartu "Lihat detail stok dan keuangan" dihapus dari dashboard.

## Yang baru

- **Kartu "📦 Lihat detail stok dan keuangan →" dihapus dari dashboard.** Kartu itu hanya membuka layar Stok yang sudah ada di tab bawah, jadi sama seperti tombol aksi cepat kemarin: duplikat yang membuat dashboard penuh.
- Dashboard kini berakhir di peringatan stok: hero uang masuk, tiga kartu KPI, grafik 7 hari, dan peringatan stok. Tidak ada lagi elemen di bawahnya.
- Aturan CSS kartu detail yang sudah tidak terpakai ikut dibersihkan.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Tab bawah (Dashboard, Transaksi, Stok, Pengaturan) tetap seperti sebelumnya; detail stok dan keuangan tetap bisa dibuka lewat tab Stok.
- Aplikasi kasir (kasir.html) tidak berubah.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: kartu detail tidak lagi ada di dashboard, dan pindah tab serta alur jual tetap jalan. Uji dashboard lama dan uji kasir tetap lolos.
