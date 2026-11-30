# Struk Pom Mini — v1.1 (2026-11-30)

Dashboard pemilik di layar utama dibuat ulang jadi lebih modern dan menarik.

## Yang baru

- **Hero gradient** (indigo → biru langit): uang masuk hari ini besar-besar, di bawahnya jumlah transaksi dan liter terjual hari ini.
- **Badge vs kemarin**: naik/turun uang masuk hari ini dibanding kemarin, dalam persen (mis. ▲ +150%).
- **3 kartu KPI** di dalam hero: stok saat ini, liter keluar hari ini, laba bersih hari ini (uang masuk − pengeluaran).
- **Grafik penjualan 7 hari terakhir**: batang SVG dengan gradasi, nilai di atas tiap batang (mis. 100 rb), nama hari di bawah, batang hari ini ditonjolkan.
- **Peringatan stok**: stok minus (merah), stok menipis di bawah 20 L (kuning, lengkap dengan perkiraan habis dalam ±N hari dari rata-rata penjualan), stok aman (hijau, ±N hari ke depan).
- **Aksi cepat**: Tambah stok, Pengeluaran, Riwayat struk, Pengaturan — sekali ketuk langsung ke layarnya.
- Dua kartu atas di **Stok & Keuangan** disamakan gayanya (latar gradasi lembut).
- Label **"Versi aplikasi v1.1"** di bawah Pengaturan, untuk memeriksa versi yang terpasang.

## Yang tidak berubah

- Alur transaksi, pembayaran, cetak Bluetooth, gambar struk, stok, pengeluaran, dan sinkron Supabase tidak disentuh.
- Dashboard tetap di layar utama, di atas formulir transaksi, dan hanya terlihat oleh pemilik.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (3 kasus): hari normal (uang masuk Rp100.000, 3 transaksi, 10 L, laba Rp85.000, stok 80 L, badge +150%, grafik 7 batang, "Stok aman ±12 hari"), stok menipis (stok 11 L, peringatan + "±1 hari"), dan data kosong (tampil Rp0, grafik tetap 7 batang, tanpa NaN). Semua lolos.
- Tidak ada lagi referensi ke id lama (kMasuk/kKeluar/kBersih) dan class `.tiga` yang sudah tidak dipakai dihapus.

## Catatan

- File asli yang diunggah disimpan sebagai `index-v1-asli.html`.
- `manifest.json` dan `sw.js` ternyata sudah ada di repo (hanya tidak ikut dalam file yang diunggah ke saya) — PWA-nya sudah lengkap, tinggal dorong v1.1 ke repo.
- Kasir masih belum bisa masuk: layar masuk hanya menampilkan akun pemilik (lihat catatan di v1.0).
