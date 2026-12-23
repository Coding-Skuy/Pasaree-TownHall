> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FSD/30-kontrak.md` (templat)

# FSD 30 — Kontrak API dan Event

Isi request dan response lengkap: [`produk/20-kontrak-api-KMP-mobile.md`](../../../../produk/20-kontrak-api-KMP-mobile.md) dan [`produk/21-kontrak-api-web-bun.md`](../../../../produk/21-kontrak-api-web-bun.md). Tidak ada kontrak yang berubah di v1.0.1.

## Konvensi

- Basis: `https://api.pasaree.chefgenie.id/v1`. Format JSON, uang integer rupiah, paginasi cursor.
- Autentikasi: Bearer JWT audiens `pasaree`.
- Galat baku: `{ "kode", "pesan", "detail" }`.

## Endpoint

| Kelompok | Endpoint |
|---|---|
| Katalog | `GET /katalog/produk`, `GET /katalog/produk/{id}`, `GET /katalog/lapak/{slug}` |
| Belanja | `PUT /keranjang`, `POST /checkout/pratinjau`, `POST /pesanan`, `POST /pesanan/{id}/bayar` |
| Pesanan pembeli | `GET /pesanan`, `GET /pesanan/{id}`, `POST /pesanan/{id}/konfirmasi-terima`, `POST /ulasan` |
| Trip | `GET /trip` (proksi Lumbung, cache 60 detik) |
| Lapak | `GET /web/lapak-saya`, `PATCH /web/lapak/{id}` |
| Produk lapak | `POST /web/produk/draf`, `PUT /web/produk/{id}`, `POST /web/produk/{id}/ajukan-kurasi`, `GET /web/produk`, `POST /web/media/presigned` |
| Stok dan harga | `PATCH /web/varian/{id}/stok`, `PATCH /web/varian/{id}/harga` |
| Pesanan lapak | `GET /web/pesanan-masuk`, `POST /web/pesanan-masuk/{sub_id}/konfirmasi`, `POST /web/pesanan-masuk/{sub_id}/serah-trip` |
| Kurator dan admin | `GET /web/kurasi/antrean`, `POST /web/kurasi/{produk_id}/keputusan`, `PATCH /web/admin/komisi` |

## Event

Pasaree memakai registry Titeny (KONTEKS §3) dan tidak membuat `event_type` sendiri. `source` diisi `pasaree`.

## Batasan

Perubahan kontrak wajib lewat bump versi dan ADR di repo backend.
