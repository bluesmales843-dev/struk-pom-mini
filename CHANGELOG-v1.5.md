# Struk Pom Mini — v1.5 (2026-11-30)

Tab bawah dirapikan.

## Yang baru

- **Tab bawah kini ikon di atas label** (seperti menu aplikasi pada umumnya): ikon 📊 ⛽ 📦 ⚙️ di atas, tulisan di bawah, semua tombol sama tinggi dan rata.
- Label tab **"Stok & Keuangan" disingkat jadi "Stok"**: tulisan panjang itu turun ke dua baris dan membuat tab tidak rata. Layar yang dibuka tetap "📦 Stok & keuangan" seperti sebelumnya.
- Ruang bawah konten dinaikkan sedikit supaya tombol Bayar tidak menutupi isi saat tab lebih tinggi.

## Yang tidak berubah

- Keempat tab (Dashboard, Transaksi, Stok, Pengaturan) dan fungsinya tetap sama.
- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Aplikasi kasir (kasir.html) tidak berubah.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM: keempat tombol tab memakai ikon di atas label, label Stok satu baris, pindah tab dan alur jual tetap jalan. Uji dashboard lama dan uji kasir tetap lolos.
