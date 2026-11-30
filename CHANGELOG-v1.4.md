# Struk Pom Mini — v1.4 (2026-11-30)

Tab bawah pemilik kini 4 tombol, dan judul Dashboard memakai nama usaha.

## Yang baru

- **Tab bawah 4 tombol**: **📊 Dashboard**, **⛽ Transaksi**, **📦 Stok & Keuangan**, **⚙️ Pengaturan**. Tombol Pengaturan dan Stok & Keuangan yang tadinya ikon kecil di atas (⚙️ dan 📦) kini pindah ke bawah, berdampingan dengan Dashboard dan Transaksi.
- Tab bawah tetap terlihat di layar Dashboard, Transaksi, Stok & Keuangan, dan Pengaturan; tombol yang aktif menyala biru. Di layar pembayaran dan login, tab bawah disembunyikan seperti sebelumnya.
- **Judul Dashboard memakai nama usaha**: di atas layar Dashboard kini tertulis **⛽ POM MINI ARIQ** (diambil dari nama usaha di Pengaturan) dengan logo mesin pom bensin, bukan lagi "📊 Dashboard". Judul di tab lain tidak berubah.
- Ikon header lama (📦 dan ⚙️) dihapus.

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Pintasan di dalam Dashboard (tombol aksi cepat dan tautan "Lihat detail stok dan keuangan") tetap berfungsi dan mengarah ke tab yang sama.
- Aplikasi kasir (kasir.html) tidak berubah.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: masuk → tab Dashboard dengan judul nama usaha + ⛽; hash #trx / #stok / #pengaturan → tab yang sesuai aktif; ketuk keempat tombol tab berpindah; jual Rp20.000 dari tab Transaksi kembali ke tab Transaksi dan dashboard terperbarui. Uji dashboard lama dan uji kasir tetap lolos.
