# Struk Pom Mini — v1.6 (2026-11-30)

Empat tombol aksi cepat di dashboard dihapus.

## Yang baru

- **Tombol Tambah stok, Pengeluaran, Riwayat struk, dan Pengaturan di dashboard dihapus.** Keempatnya hanya membuka layar yang sudah ada di tab bawah (tiga pertama → tab Stok, terakhir → tab Pengaturan), jadi cuma duplikat dan membuat dashboard penuh.
- Dashboard kini ringkasan murni: hero uang masuk, tiga kartu KPI, grafik 7 hari, dan peringatan stok, ditambah tautan kecil "Lihat detail stok dan keuangan →" yang tetap ada.
- Aturan CSS tombol aksi cepat yang sudah tidak terpakai ikut dibersihkan.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Tab bawah (Dashboard, Transaksi, Stok, Pengaturan) tetap seperti sebelumnya.
- Aplikasi kasir (kasir.html) tidak berubah.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: dashboard tidak lagi berisi tombol aksi cepat, tautan detail tetap ada, pindah tab dan alur jual tetap jalan. Uji dashboard lama dan uji kasir tetap lolos.
