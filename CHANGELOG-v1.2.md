# Struk Pom Mini — v1.2 (2026-11-30)

Dashboard pemilik dibuat ulang: lebih modern dan keren.

## Yang baru

- **Hero gelap premium**: gradasi biru gelap (navy → indigo → biru) dengan lingkaran cahaya (glow) biru dan ungu, angka uang masuk lebih besar, dan tanggal hari ini di bawah hero.
- **Tiga kartu KPI terpisah** di bawah hero (kartu putih berbayangan lembut, lengkap dengan ikon 🛢️ ⛽ 💰): stok saat ini, liter keluar, laba bersih hari ini.
- **Grafik 7 hari lebih hidup**: garis grid halus, batang hari ini bercahaya (glow), dan grafik sedikit lebih tinggi.
- **Animasi masuk halus**: hero, kartu KPI, grafik, peringatan, dan aksi cepat muncul berurutan saat dashboard dibuka atau diperbarui.
- Tombol aksi cepat kini kartu putih berbayangan, bukan lagi latar ungu muda.

## Yang tidak berubah

- Semua angka dan logika sama (uang masuk, transaksi, liter, laba, peringatan stok, perkiraan habis). Hanya tampilan.
- Alur transaksi, pembayaran, cetak, stok, pengeluaran, dan sinkron tetap sama.

## Verifikasi

- `node --check` lolos untuk ketiga blok script.
- Uji Node dengan mock DOM (hari normal, stok menipis, data kosong) lolos, termasuk pemeriksaan elemen baru (heroGlow, kpiGrid, fGlow).
