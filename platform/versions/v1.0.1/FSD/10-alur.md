> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FSD/10-alur.md` (templat)

# FSD 10 — Alur Sistem

## Status produk

`DRAF → MENUNGGU_KURASI → TAYANG`

| Dari | Pemicu | Ke |
|---|---|---|
| `MENUNGGU_KURASI` | kurator minta perbaikan | `PERLU_REVISI` |
| `PERLU_REVISI` | diajukan ulang maksimal 7 hari | `MENUNGGU_KURASI` |
| `PERLU_REVISI` | lewat 7 hari | `ARSIP` |
| `TAYANG` | stok 0 | `NONAKTIF_STOK_0` |
| `NONAKTIF_STOK_0` | stok diisi | `TAYANG` |
| `TAYANG` | pelanggaran | `TAKEDOWN` |

## Status pesanan

`DRAF_KERANJANG → DIPESAN → DIBAYAR → DIKONFIRMASI_LAPAK → DISERAHKAN_KE_TRIP → DITERIMA_PEMBELI → SELESAI`

- `DIBATALKAN` bisa terjadi dari `DIPESAN`, `DIBAYAR`, atau `DIKONFIRMASI_LAPAK`.
- `DIKEMBALIKAN` hanya dari `DITERIMA_PEMBELI`, maksimal 1x24 jam, khusus non-pangan segar. Pangan segar hanya bila salah kirim atau basi saat diterima, dengan bukti foto maksimal 3 jam.
- Konfirmasi terima berjalan otomatis 2x24 jam setelah trip tiba.

## Urutan dana

1. Pembayaran berhasil: dana ditahan dengan `escrow_id`.
2. Serah-terima trip tercatat: escrow dilepas ke proses payout.
3. Lumbung membayar lapak T+1 hari kerja setelah dipotong komisi.
4. Retur sebelum escrow lepas diselesaikan dari escrow; sesudahnya dipotong dari payout berikutnya.

## Ketidaksesuaian yang perlu diputuskan

- Pelepasan dana: [`produk/10-alur-beli.md`](../../../../produk/10-alur-beli.md) §3 menyebut dana dilepas saat pembeli mengonfirmasi terima, sedangkan BR-303 dan [`keuangan/10-komisi-transparan.md`](../../../../keuangan/10-komisi-transparan.md) §3 menyebut saat serah-terima trip. Dokumen ini mengikuti BR-303 sampai ada keputusan.

## Batasan

Dokumen ini memuat perilaku sistem. Kebutuhan bisnis ada di BRD.
