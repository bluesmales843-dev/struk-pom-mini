# Struk Pom Mini — v1.10 (2026-11-30)

Empat tema warna aplikasi: Biru, Hijau, Ungu, dan Oranye.

## Yang baru

- **Pemilih tema di Pengaturan**: kartu "🎨 Tema aplikasi" dengan empat pilihan berwarna — Biru (tampilan lama), Hijau, Ungu, dan Oranye. Ketuk salah satu, warna aplikasi langsung berubah.
- **Tema mengubah seluruh tampilan**: warna kepala halaman, kartu hero dashboard, tombol utama dan sekunder, tab bawah yang aktif, tautan, cincin fokus, dan grafik 7 hari — semuanya mengikuti tema yang dipilih.
- **Gambar struk ikut bertema**: gambar struk yang dibagikan ke WhatsApp memakai warna tema yang sama (aksen dan latar lembutnya).
- **Warna bilah peramban ikut berubah**: warna atas (theme-color) mengikuti tema.
- **Tema tersimpan dan tersinkron**: pilihan tema disimpan di HP dan ikut tersinkron ke HP kasir lewat Supabase (kunci `tema` ditambahkan ke daftar sinkron).

## Yang tidak berubah

- Semua angka, logika, dan alur (transaksi, pembayaran, cetak, stok, pengeluaran, sinkron) tetap sama.
- Tema default adalah Biru — persis tampilan sebelumnya — jadi tidak ada yang berubah sampai pemilik memilih tema lain.
- Aplikasi kasir (kasir.html) belum bertema; masih memakai tampilan biru.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (test-tema.js, baru): tanpa tema tersimpan -> Biru; tema Hijau tersimpan -> diterapkan dan grafik hijau; tema tidak dikenal -> kembali ke Biru; ganti tema saat aplikasi jalan -> tersimpan dan grafik ikut berubah. Uji dashboard, tab, dan kasir tetap lolos.
