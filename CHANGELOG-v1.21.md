# v1.21 — Dukungan aplikasi native Android (2026-11-30)

- Aplikasi web kini mengenali jembatan native `window.AndroidPrint` (aplikasi Android native): bila ada, cetak struk dikirim langsung lewat Bluetooth SPP native ke printer (tanpa Web Bluetooth dan tanpa RawBT).
- Tombol "Cari printer" di aplikasi native membuka pemilih printer native (daftar perangkat Bluetooth yang sudah dipasangkan); tombol "Tes cetak" mencetak tes lewat jalur native; dan pilihan "Selalu cetak lewat RawBT" disembunyikan karena tidak relevan di aplikasi native.
- Di browser dan aplikasi TWA biasa, perilaku tidak berubah sama sekali: cetak tetap lewat Web Bluetooth (BLE) atau RawBT seperti sebelumnya.
