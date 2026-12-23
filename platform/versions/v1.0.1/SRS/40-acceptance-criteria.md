> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `SRS/40-acceptance-criteria.md` (templat)

# SRS 40 — Acceptance Criteria (QA Gate)

QA-001 sampai QA-003 dari v1.0.0 tetap berlaku. Skenario berikut menambah isi domainnya.

| Kode | Skenario | Hasil yang wajib |
|---|---|---|
| QA-101 | Ajukan produk pangan tanpa alergen | ditolak cek otomatis dengan pesan di kolom alergen |
| QA-102 | Harga naik 25% pada produk tayang | tercatat di riwayat dan ditandai kurasi ulang ringan |
| QA-103 | Stok menjadi 0 | produk tidak bisa masuk keranjang |
| QA-104 | Subtotal Rp56.000, ongkir Rp8.000 | total Rp66.000 termasuk biaya layanan Rp2.000 |
| QA-105 | Komisi 8% untuk harga Rp18.500, qty 3 | komisi `floor(55.500 x 8 / 100)` = Rp4.440 |
| QA-106 | Pembayaran dikirim ulang dengan kunci sama | respons sama, tidak ada tagihan kedua |
| QA-107 | Tidak dibayar 30 menit | pesanan batal dan kunci stok dilepas |
| QA-108 | Lapak tidak konfirmasi 2 jam kerja | pesanan batal dan dana kembali penuh |
| QA-109 | JWT dengan audiens selain `pasaree` | ditolak 401 |

## Batasan

Rilis diblokir bila satu skenario gagal.
