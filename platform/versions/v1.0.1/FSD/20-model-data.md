> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FSD/20-model-data.md` (templat)

# FSD 20 — Model Data

Definisi kolom lengkap: [`katalog/10-model-data.md`](../../../../katalog/10-model-data.md). Dokumen ini hanya mengunci entitas dan aturannya agar tidak ada dua salinan skema.

## Entitas

| Entitas | Relasi | Catatan |
|---|---|---|
| Produsen | 1 ke 1 Lapak aktif | jenis: `PERORANGAN`, `UMKM`, `KOPERASI`, `DAPUR_BERSAMA` |
| Lapak | 1 ke banyak Produk | status: `AKTIF`, `BEKU`, `TUTUP` |
| Produk | 1 ke banyak VarianProduk dan MediaProduk | tepat 1 media utama |
| VarianProduk | dipakai ItemPesanan | menyimpan harga, stok, dan berat kirim |
| HargaRiwayat | milik VarianProduk | hanya bisa ditambah |
| Pesanan | 1 ke banyak sub-pesanan per lapak | sub-pesanan punya status sendiri |

## Aturan data

1. ID publik memakai ULID. Waktu memakai ISO-8601 UTC. Uang memakai integer rupiah.
2. Slug lapak dan SKU tidak berubah setelah produk pertama tayang.
3. Produk yang dihapus menjadi `ARSIP`; datanya tetap ada untuk audit.
4. Konflik stok dimenangkan server.
5. Semua data disimpan di basis data `pasaree`; divisi lain tidak menulis ke sini.

## Batasan

Istilah "Produsen" di skema berlaku untuk semua kelompok penjual. Penambahan jenis khusus pedagang keliling dan kios pasar menunggu keputusan bisnis.
