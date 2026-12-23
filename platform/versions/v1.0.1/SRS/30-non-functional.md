> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `SRS/30-non-functional.md` (templat)

# SRS 30 — Kebutuhan Non-Fungsional

- NFR-001 Keamanan: JWT audiens `pasaree`; token dengan audiens lain ditolak. Service key ke Lumbung memakai hak minimal.
- NFR-002 Isolasi: hanya basis data `pasaree` yang ditulis.
- NFR-003 Idempotensi: pembayaran dan semua mutasi web aman dikirim ulang.
- NFR-004 Ketersediaan: bila Lumbung tidak merespons, daftar trip memakai cache dengan tanda `basi`; checkout tanpa trip valid diblokir.
- NFR-005 Audit: keputusan kurasi, perubahan harga, tarif, dan transaksi bisa ditelusuri; jejak audit keuangan disimpan 2 tahun.
- NFR-006 Kesegaran: produk yang disetujui tampil di katalog maksimal 5 menit.

## Batasan

Target waktu respons API belum ditetapkan di dokumen sumber dan harus diputuskan sebelum coding.
