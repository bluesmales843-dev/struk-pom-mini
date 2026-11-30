# Struk Pom Mini — v1.7 (2026-11-30)

Dashboard dipoles lagi: kartu KPI berchip warna, ringkasan total 7 hari, dan tautan detail jadi kartu.

## Yang baru

- **Kartu KPI berchip warna**: ikon di tiap kartu kini duduk di atas lingkaran warna lembut — biru untuk stok, biru muda untuk liter keluar, hijau untuk laba bersih — dan angka dibuat sedikit lebih besar.
- **Ringkasan total 7 hari di grafik**: di bawah judul "Penjualan 7 hari terakhir" kini tertulis total seminggu, misal "Total 7 hari: Rp200.000 • 20,00 L", dihitung dari data yang sama dengan grafik.
- **Tautan detail jadi kartu**: "Lihat detail stok dan keuangan" yang tadinya teks polos kini kartu putih berbayangan dengan ikon 📦 dan panah →, sejajar dengan bahasa kartu-kartu lainnya.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Tab bawah (Dashboard, Transaksi, Stok, Pengaturan) tetap seperti sebelumnya.
- Aplikasi kasir (kasir.html) tidak berubah.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: chip ikon berwarna ada, total 7 hari benar (Rp200.000 / 20,00 L pada data uji), tautan detail berbentuk kartu, dan tidak ada NaN. Uji tab dan uji kasir tetap lolos.
