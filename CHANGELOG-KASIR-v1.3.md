# Kasir Pom Mini — v1.3 (2026-11-30)

Layar utama kasir dirapikan.

## Yang baru

- **Baris info kasir jadi strip**: baris "Kasir: Kasir 1 • Ganti kasir (PIN pemilik) • Keluar" yang tadinya teks abu-abu melayang kini menjadi strip lembut sewarna tema, dengan nama kasir tebal dan gelap — sejajar dengan bahasa desain kartu lainnya. Baris usaha di bawahnya ("KING FATIH • Pertalite • Rp13.000/L") diberi jarak yang lebih lega.
- **Tombol mode aktif berbayang**: tombol "Isi per Rupiah" / "Isi per Liter" yang sedang aktif kini punya bayangan lembut sewarna tema, jadi lebih jelas mana yang terpilih.
- **Tombol bagikan struk tidak lagi menempel kartu**: tombol "🖼️ Bagikan gambar struk terakhir" yang muncul setelah transaksi diberi jarak bawah, jadi tidak menempel ke kartu Pratinjau struk.
- **Ruang bawah lebih lega**: padding bawah layar utama ditambah (100px → 120px) supaya baris versi aplikasi dan tombol terakhir tidak terasa mepet ke tombol Bayar yang menempel di bawah.

## Yang tidak berubah

- Semua alur kasir (login kasir, mode Rupiah/Liter, penjualan, cetak, "Selesai tanpa cetak", printer, sinkron, tema mengikuti pemilik) tetap sama.
- Tidak ada teks atau tombol yang diubah isinya; hanya tampilan.
- Aplikasi pemilik (index.html) tidak berubah pada versi ini.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-kasir.js): strip info kasir dan jarak tombol bagikan ada; uji jual/cetak, login kasir, dan tema tetap lolos, begitu juga seluruh uji aplikasi pemilik.
