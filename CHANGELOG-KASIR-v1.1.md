# Kasir Pom Mini — v1.1 (2026-11-30)

Penyelarasan dengan aplikasi pemilik v1.1.

## Yang baru

- **Bagikan gambar struk ke WhatsApp**: setelah transaksi selesai, tombol "🖼️ Bagikan gambar struk terakhir" muncul di layar utama; bila cetak gagal, tombol "🖼️ Bagikan gambar struk" muncul di layar pembayaran. Gambar dibuat dari pratinjau struk, sama seperti di aplikasi pemilik.
- Label **"Versi aplikasi v1.1"** di bawah layar utama, untuk memeriksa versi yang terpasang.

## Yang tidak berubah

- Alur kasir tetap sama: masuk kasir (PIN), tombol Isi per Rupiah / Isi per Liter, cetak Bluetooth, selesai tanpa cetak, ganti kasir (PIN pemilik), sinkron Supabase.
- Dashboard pemilik tetap hanya ada di aplikasi pemilik, bukan di aplikasi kasir.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: login Kasir 1, ganti mode Rupiah/Liter, jual Rp26.000 bayar Rp30.000 (cetak gagal tanpa Bluetooth → RawBT → selesai, gambar struk terakhir tersimpan), selesai tanpa cetak Rp13.000, layar login tanpa kasir menampilkan "Belum ada kasir". Semua lolos.
- File asli sebelum perubahan disimpan sebagai `kasir-v1-asli.html`.
