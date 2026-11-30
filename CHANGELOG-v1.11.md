# Struk Pom Mini — v1.11 (2026-11-30)

Kolom plat nomor kendaraan pada setiap penjualan.

## Yang baru

- **Kolom plat nomor di form Transaksi**: di bawah tombol cepat ada kolom baru "Plat nomor kendaraan (opsional)", contoh "B 1234 ABC". Huruf otomatis diubah menjadi kapital. Boleh dikosongkan — penjualan tetap jalan bila pelanggan tidak menyebutkan plat.
- **Plat tampil di struk**: bila diisi, struk menampilkan baris "Plat nomor" di bawah baris Produk — di pratinjau, di struk cetak, dan di gambar struk yang dibagikan.
- **Plat tersimpan bersama transaksi**: plat disimpan di catatan transaksi, jadi ikut tersinkron ke HP kasir dan sebaliknya. Di Riwayat struk, baris transaksi menampilkan platnya, dan struk yang dibuka ulang dari riwayat tetap menampilkan plat yang tercatat saat penjualan.
- **Plat dikosongkan setelah selesai**: setelah transaksi selesai, kolom plat dikosongkan otomatis supaya tidak terbawa ke pelanggan berikutnya.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron, tema) tetap sama.
- Transaksi lama (sebelum versi ini) tetap tampil seperti sebelumnya, tanpa baris plat.
- Aplikasi kasir (kasir.html) mendapat kolom yang sama pada v1.4.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-tabs.js): jual dengan plat "b 1234 abc" -> pratinjau menampilkan "Plat nomor / B 1234 ABC", snapshot transaksi menyimpan plat kapital, kolom plat kosong setelah selesai, dan baris riwayat menampilkan plat. Uji dashboard, tab, dan tema tetap lolos.
