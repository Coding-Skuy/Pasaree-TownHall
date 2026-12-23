> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `PRD/10-pengguna.md` (templat)

# PRD 10 — Pengguna Pasaree

## Daftar Peran

| Peran | Kebutuhan utama | Kanal |
|---|---|---|
| Pembeli | mencari produk, membandingkan lapak, membayar, melacak pesanan | aplikasi mobile |
| Pemilik lapak (produsen lokal, pedagang pasar, pedagang keliling) | menayangkan produk, mengatur stok dan harga, menerima pesanan, melihat komisi | web lapak |
| Operator lapak | membantu mengisi draf dan stok | web lapak |
| Kurator | memeriksa antrean produk dan menurunkan produk bermasalah | web admin |
| Admin | mengelola kategori, tarif komisi, dan takedown permanen | web admin |

## Hak Akses

- Pembeli hanya melihat pesanannya sendiri dan tidak punya fungsi tayang produk.
- Pemilik lapak hanya mengelola lapaknya. Operator tidak boleh mengubah rekening payout.
- Kurator dan admin melihat semua lapak; setiap keputusan tercatat di audit.
- Autentikasi memakai JWT audiens `pasaree`: akses 15 menit dan refresh 7 hari.

## Batasan

Dokumen ini hanya memuat peran dan hak akses. Peran sopir dan gudang diatur Lumbung-TownHall.
