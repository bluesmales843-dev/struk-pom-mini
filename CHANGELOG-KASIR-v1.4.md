# Kasir Pom Mini — v1.4 (2026-11-30)

Kolom plat nomor kendaraan pada setiap penjualan.

## Yang baru

- **Kolom plat nomor di form Transaksi**: di bawah tombol cepat ada kolom baru "Plat nomor kendaraan (opsional)", contoh "B 1234 ABC". Huruf otomatis diubah menjadi kapital. Boleh dikosongkan — penjualan tetap jalan bila pelanggan tidak menyebutkan plat.
- **Plat tampil di struk**: bila diisi, struk menampilkan baris "Plat nomor" di bawah baris Produk — di pratinjau, di struk cetak, dan di gambar struk yang dibagikan.
- **Plat tersimpan bersama transaksi**: plat disimpan di catatan transaksi (snapshot struk), jadi pemilik bisa melihat platnya saat membuka ulang struk dari Riwayat struk.
- **Plat dikosongkan setelah selesai**: setelah transaksi selesai, kolom plat dikosongkan otomatis supaya tidak terbawa ke pelanggan berikutnya. Mengganti mode (Rupiah/Liter) tidak mengosongkan plat.

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema mengikuti pemilik) tetap sama.
- Aplikasi pemilik (index.html) mendapat kolom yang sama pada v1.11, termasuk plat di baris Riwayat struk.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-kasir.js): jual dengan plat "b 1234 abc" -> pratinjau menampilkan "Plat nomor / B 1234 ABC", struk tersimpan dan snapshot menyimpan plat kapital, kolom plat kosong setelah selesai, dan penjualan berikutnya tidak membawa plat. Uji jual/cetak, login kasir, dan tema tetap lolos.
