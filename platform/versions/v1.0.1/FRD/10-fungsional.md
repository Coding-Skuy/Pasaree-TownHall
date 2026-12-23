> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FRD/10-fungsional.md` (templat)

# FRD 10 — Kebutuhan Fungsional

## Lapak dan kurasi

- FR-101 Sistem mencatat pendaftaran lapak dan status verifikasinya. (BR-101)
- FR-102 Sistem menjalankan cek otomatis saat produk diajukan: judul memuat berat/isi, harga kelipatan Rp500, stok bilangan bulat, foto minimal 800x800, label pangan lengkap, dan kemiripan judul di bawah 85%. (BR-103, US-001)
- FR-103 Sistem menyediakan antrean kurasi FIFO dengan prioritas pangan segar. (US-002)
- FR-104 Sistem mencatat setiap keputusan kurasi secara permanen. (US-002)
- FR-105 Sistem menandai kurasi ulang ringan bila harga berubah lebih dari 20% atau foto utama diganti. (BR-203)

## Katalog

- FR-201 Sistem menampilkan pencarian dan penyaringan berdasarkan kategori, tag, dan lapak.
- FR-202 Sistem menonaktifkan produk saat stok 0 dan menayangkannya kembali saat stok diisi. (BR-203)
- FR-203 Sistem menampilkan trip Lumbung yang tersedia dan menandai data yang sudah basi. (BR-205)

## Transaksi

- FR-301 Sistem menghitung pratinjau checkout di server. (US-003)
- FR-302 Sistem mengunci stok 30 menit selama menunggu pembayaran.
- FR-303 Sistem memecah checkout menjadi sub-pesanan per lapak. (US-004)
- FR-304 Sistem memproses pembayaran secara idempoten sehingga kirim ulang tidak menagih dua kali.
- FR-305 Sistem membatalkan pesanan yang tidak dikonfirmasi tepat waktu dan mengembalikan dana. (US-005)
- FR-306 Sistem menahan dana sampai serah-terima trip tercatat, lalu meneruskan payout ke Lumbung. (BR-303, US-006)
- FR-307 Sistem menghitung komisi per baris dengan pembulatan ke bawah. (BR-302)
- FR-308 Sistem merekonsiliasi transaksi harian dengan Lumbung dan membuat tiket bila selisih lebih dari Rp1.000. (BR-304)

## Batasan

FRD tidak menentukan cara implementasi.
