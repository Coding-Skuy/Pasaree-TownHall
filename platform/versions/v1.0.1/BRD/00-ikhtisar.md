> Versi: v1.0.1 | Status: draft | Menggantikan: bagian yang disebut di bawah dari v1.0.0 `BRD/00-ikhtisar.md`

# BRD 00 — Ikhtisar Pasaree

Kategori: **Marketplace & Commerce**

## Core bisnis

Pasaree adalah pasar digital tempat pedagang keliling, pedagang pasar tradisional, dan produsen lokal berjualan.

## Masalah yang diselesaikan

Penjual kecil sulit menjangkau pembeli di luar lokasinya, dan pembeli sulit menemukan produk lokal yang jujur mutu serta harganya.

## Pengguna

| Pengguna | Manfaat |
|---|---|
| Produsen lokal | membuka lapak dan menjual produknya langsung |
| Pedagang pasar tradisional | menjangkau pembeli di luar pasar fisik |
| Pedagang keliling | punya etalase digital selain rute hariannya |
| Pembeli | menemukan produk lokal dengan harga tampil sama dengan harga bayar |
| Kurator | menjaga kejujuran katalog dan keamanan pangan |

## Kebutuhan bisnis inti

- CB-001 Pasaree wajib melayani tiga kelompok penjual: pedagang keliling, pedagang pasar tradisional, dan produsen lokal.
- CB-002 Setiap lapak dan produk wajib lolos kurasi sebelum tayang.
- CB-003 Harga tampil wajib sama dengan harga barang yang dibayar; ongkir dan biaya layanan ditulis terpisah.
- CB-004 Pengiriman fisik wajib lewat trip Lumbung; Pasaree tidak membangun armada atau gudang sendiri.

Kode `CB` (core bisnis) dipakai agar tidak bentrok dengan nomor `BR` di v1.0.0.

## Batas fase MVP

- Prioritas kurasi: produsen lokal dalam radius layanan Lumbung.
- Semua kelompok penjual memakai kriteria lapak yang sama; belum ada alur khusus pedagang keliling atau kios pasar.
- Pembelian lewat aplikasi mobile, pengelolaan lapak lewat web.

Alur khusus pedagang keliling dan kios pasar tradisional termasuk core bisnis, tetapi belum dirancang dan belum dijadwalkan.

## Sumber pendapatan

Komisi 8% dari lapak (paket hampers 10%, lapak baru 5% selama 30 hari) dan biaya layanan pembeli Rp2.000 per checkout. Rinciannya di v1.0.0 `BRD/30-keuangan-komisi.md`.

## Hubungan dengan divisi lain

- Lumbung menyediakan trip dan mengeksekusi payout.
- Titeny membaca harga dan transaksi, lalu memberi prediksi kembali.
- Berbeda dari TitipO: Pasaree adalah pasar dengan banyak lapak, sedangkan TitipO adalah titipan ke satu pedagang langganan.

Pasaree tetap punya core bisnis sendiri. Hubungan antar-divisi memperkuat layanannya, bukan menggantikannya.

## Belum diputuskan

- Kriteria minimal 3 produk aktif dan skor higiene 80 mungkin terlalu berat bagi pedagang keliling. Perlu diputuskan apakah ada kriteria khusus.

## Yang tetap berlaku dari v1.0.0

BRD ikhtisar v1.0.0 hanya templat, jadi seluruh isinya digantikan dokumen ini. BRD lain mengikuti daftar di [README v1.0.1](../README.md).
