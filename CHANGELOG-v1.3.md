# Struk Pom Mini — v1.3 (2026-11-30)

Menu transaksi pemilik dipisah dari dashboard.

## Yang baru

- **Tab bawah di layar utama pemilik**: dua tombol **📊 Dashboard** dan **⛽ Transaksi** di bawah layar, selalu terlihat saat masuk sebagai pemilik.
  - Tab **Dashboard**: hero uang masuk hari ini, tiga kartu KPI, grafik 7 hari, peringatan stok, dan aksi cepat (Tambah stok, Pengeluaran, Riwayat struk, Pengaturan).
  - Tab **Transaksi**: form jual seperti sebelumnya — cara isi (Nominal/Liter), jumlah, tombol cepat 10rb–50rb, pratinjau struk, dan tombol Bayar.
- Pemilik masuk langsung ke tab **Dashboard**. Judul layar ikut berubah mengikuti tab.
- Setelah transaksi selesai (cetak atau tanpa cetak), pemilik kembali ke tab **Transaksi** supaya bisa langsung melayani pembeli berikutnya; angka di Dashboard ikut terperbarui.
- Tombol **Bayar** hanya muncul di tab Transaksi.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Aplikasi kasir (kasir.html) tidak berubah — di sana memang sudah hanya ada menu transaksi.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: masuk → tab Dashboard; hash #trx → tab Transaksi; ketuk tombol tab berpindah; jual Rp20.000 dari tab Transaksi (cetak gagal tanpa Bluetooth → RawBT → selesai) kembali ke tab Transaksi dan dashboard menampilkan Rp20.000 / 1 transaksi. Uji dashboard lama dan uji kasir tetap lolos.
