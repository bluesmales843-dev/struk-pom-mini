# Kasir v1.11 — Logo Pertamina di struk (2026-11-30)

- Logo Pertamina kini tampil di struk: di atas nama usaha pada pratinjau struk, pada gambar struk yang dibagikan ke WhatsApp, dan pada struk yang dicetak.
- Struk cetak: logo diubah menjadi raster 1-bit ESC/POS (GS v 0, lebar 336 titik) dan dicetak di tengah sebelum isi struk; raster disiapkan sekali saat aplikasi dimuat.
- `kirim()` kini mengirim byte Latin-1 apa adanya (sebelumnya TextEncoder/UTF-8) agar byte raster bernilai >=128 tidak rusak saat cetak langsung via Bluetooth.
- Tombol "Tes cetak via RawBT" kini ikut mencetak logo, jadi logo bisa dites tanpa harus melakukan penjualan.
- Logo disematkan sebagai data URI di dalam file, jadi tetap tampil saat offline.
