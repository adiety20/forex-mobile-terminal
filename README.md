# Forex Mobile Terminal

Dashboard forex ramah ponsel berisi chart TradingView untuk enam pasangan mayor dan materi strategi edukasi dalam mode simulasi.

## Menjalankan

Buka `index.html` di browser atau deploy repo ini melalui GitHub Pages (workflow GitHub Actions).

## Batasan penting

- Harga/chart dimuat dari widget TradingView. Ketersediaan instrumen, pembaruan, dan jeda data mengikuti TradingView serta penyedia datanya.
- Kartu strategi adalah materi edukasi statis, bukan sinyal otomatis. Widget chart eksternal tidak memasok OHLC ke kode situs.
- Situs ini tidak terhubung ke broker dan tidak mengeksekusi order. Jangan masukkan API key atau kredensial broker.
- GitHub Pages gratis untuk situs statis, tetapi tidak menjamin SLA uptime 24/7. Situs hanya tersedia saat layanan GitHub dan penyedia chart berfungsi.

## Deploy

Workflow `.github/workflows/pages.yml` menerbitkan isi repo ke GitHub Pages setiap ada push ke `main`.
