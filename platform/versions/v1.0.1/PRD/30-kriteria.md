> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `PRD/30-kriteria.md` (templat)

# PRD 30 — Kriteria Keberhasilan

## Cerita Pengguna dan Acceptance

- US-001 Sebagai pemilik lapak saya mengajukan produk sehingga bisa dijual. Acceptance: cek otomatis menampilkan kesalahan per kolom; draf yang lolos berstatus `MENUNGGU_KURASI`; keputusan kurator keluar maksimal 2x24 jam kerja.
- US-002 Sebagai kurator saya memutus antrean sehingga katalog tetap jujur. Acceptance: pangan segar didahulukan; revisi dan tolak wajib beralasan; keputusan menyimpan pelaku, waktu, dan salinan konten.
- US-003 Sebagai pembeli saya melihat total sebelum membayar sehingga tidak ada biaya tersembunyi. Acceptance: pratinjau memuat subtotal, ongkir, dan biaya layanan Rp2.000; total sama dengan yang ditagih; komisi tampil sebagai info lapak dan tidak menambah total.
- US-004 Sebagai pembeli saya belanja dari banyak lapak dalam satu checkout. Acceptance: pesanan dipecah per lapak dengan status masing-masing; ongkir dihitung per trip.
- US-005 Sebagai pemilik lapak saya mengonfirmasi pesanan tepat waktu. Acceptance: batas 2 jam jam kerja terlihat; lewat batas otomatis batal dan dana pembeli kembali penuh.
- US-006 Sebagai pemilik lapak saya menerima payout yang bisa diperiksa. Acceptance: payout T+1 hari kerja; laporan memuat subtotal, komisi, dan payout per pesanan; bisa diunduh CSV.

## Non-Goals

- Tanpa armada, gudang, atau trip milik Pasaree.
- Tanpa alur khusus pedagang keliling dan kios pasar pada MVP.
- Tanpa pembelian lewat web; web hanya untuk lapak, kurator, dan admin.

## Batasan

Dokumen ini hanya memuat kriteria yang bisa diuji. Skema dan API ada di FSD.
