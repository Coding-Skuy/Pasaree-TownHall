> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `PRD/20-alur.md` (templat)

# PRD 20 — Alur Produk

## Alur penjual: dari draf sampai tayang

1. Penjual mendaftarkan lapak dan diverifikasi kurator.
2. Penjual mengisi draf produk: judul, kategori, varian, harga, stok, foto, dan label pangan.
3. Sistem menjalankan cek otomatis. Jika gagal, draf kembali dengan pesan per kolom.
4. Kurator memutuskan setujui, revisi, atau tolak.
5. Produk yang disetujui muncul di katalog dalam 5 menit.

## Alur pembeli: dari jelajah sampai selesai

1. Pembeli menambah produk dari satu atau banyak lapak ke keranjang.
2. Pembeli memilih trip Lumbung, lalu melihat pratinjau: subtotal, ongkir, dan biaya layanan.
3. Pembeli membayar maksimal 30 menit; stok dikunci selama itu.
4. Lapak mengonfirmasi maksimal 2 jam pada jam kerja (07.00 sampai 19.00).
5. Lapak menyerahkan barang ke trip Lumbung.
6. Pembeli mengonfirmasi terima, lalu dana dilepas ke proses payout.

## Alur gagal yang wajib jelas bagi pengguna

- Stok atau harga berubah saat checkout: tampilkan angka terbaru dan minta konfirmasi ulang.
- Lapak tidak mengonfirmasi: pesanan batal dan dana kembali penuh.
- Trip penuh: pembeli memilih trip lain.

## Batasan

Aturan pembatalan dan retur lengkap ada di [`produk/10-alur-beli.md`](../../../../produk/10-alur-beli.md).
