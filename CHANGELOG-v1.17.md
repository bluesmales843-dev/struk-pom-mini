# Struk Pom Mini — v1.17 (2026-11-30)

Mode "Selalu cetak lewat RawBT" — tidak perlu lagi "Cari printer" untuk printer Bluetooth biasa.

## Yang baru

- **Pengatur "Selalu cetak lewat RawBT"** di bagian Printer Bluetooth (Pengaturan): bila dicentang, setiap "Bayar dan cetak" langsung mengirim struk ke aplikasi RawBT — tanpa membuka daftar "Cari printer", tanpa menunggu. Dibuat untuk printer Bluetooth biasa (SPP) seperti RPP02, yang memang tidak pernah muncul di daftar "Cari printer" (daftar itu hanya melihat printer BLE).
- **Pengaturan ikut tersinkron**: pilihan ini tersimpan dan tersinkron ke HP kasir, jadi kasir ikut mencetak lewat RawBT tanpa perlu mengatur sendiri.
- Pesan selesai menyesuaikan: bila struk dikirim lewat RawBT, pesannya "Struk dikirim ke RawBT" — berlaku untuk tombol "Bayar dan cetak" maupun cetak ulang dari tampilan struk.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, stok, pengeluaran, sinkron, tema, plat nomor, pencarian printer v1.12–v1.16, tombol Tes cetak via RawBT) tetap sama.
- Bila pengatur tidak dicentang, cetak berjalan seperti biasa (Bluetooth langsung dulu, RawBT ditawarkan bila gagal).
- Aplikasi kasir (kasir.html) mengikuti pengatur ini lewat sinkron pada v1.10; tidak ada pengatur sendiri di kasir.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM dan perangkat Bluetooth tiruan (test-printer.js): mode RawBT aktif -> kirim langsung lewat RawBT tanpa Bluetooth; mode mati -> gagal seperti biasa; pengatur ada di pemilik dan tersinkron ke kasir. Semua uji printer, dashboard, tab, tema, dan kasir tetap lolos.
