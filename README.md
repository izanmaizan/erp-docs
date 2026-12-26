# Nur Group ERP

> ERP web untuk tiga unit usaha (Nur Cake, Nur Bouquet, Nur Make Up) dengan ringkasan keuangan yang ditulis Gemini dan diperiksa terhadap angka di database.

| | |
|---|---|
| Pengguna | Pemilik, kasir tiap unit |
| Peran saya | Analisis kebutuhan, desain data, backend, frontend, integrasi AI, Docker |
| Platform | Web |
| Kode | Private |

![Ringkasan AI](docs/ringkasan-ai.png)

## Masalah yang diselesaikan

Tiga unit usaha punya cara jual yang berbeda: kue custom, buket siap jual, dan booking jasa rias. Aplikasi ini menyatukan pencatatannya, sehingga penjualan, modal, dan estimasi laba bisa dibaca per unit maupun gabungan.

## Fitur utama

- **Nur Cake:** kasir, kue custom dengan aturan harga, buku pesanan, lacak status.
- **Nur Bouquet:** kasir, produk, keuangan.
- **Nur Make Up:** paket layanan, jadwal booking, persediaan.
- **Grup:** dashboard, laporan penjualan bulanan, keuangan gabungan, akses per peran.

| Dashboard | Kasir Nur Cake |
|---|---|
| ![Dashboard](docs/dashboard.png) | ![Kasir Nur Cake](docs/pos-nurcake.png) |
| **Buku pesanan** | **Lacak pesanan** |
| ![Buku pesanan](docs/buku-pesanan.png) | ![Lacak pesanan](docs/lacak-pesanan.png) |
| **Kasir Nur Bouquet** | **Laporan penjualan** |
| ![Kasir Nur Bouquet](docs/pos-nurbouquet.png) | ![Laporan penjualan](docs/laporan-penjualan.png) |

## Cara kerja ringkasan AI

```mermaid
flowchart LR
  DB[(MySQL)] --> H[Backend menghitung<br/>penjualan, modal, laba]
  H --> G[Gemini menyusun kalimat]
  G --> C{Semua angka<br/>ada di data?}
  C -->|ya| R[Ringkasan AI]
  C -->|tidak atau gagal| T[Ringkasan templat<br/>angka sama]
```

- Model tidak menghitung. Angka selalu berasal dari database.
- Jawaban yang memuat angka di luar data dibuang.
- Yang dikirim ke model hanya total per unit, tanpa nama pelanggan.

## Tech stack

| Lapis | Teknologi |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Recharts |
| Backend | Node.js, Express, JWT |
| AI | Gemini API |
| Data | MySQL 8 |
| Infrastruktur | Docker Compose |

## Batasan

Estimasi laba adalah penjualan dikurangi modal produk; biaya operasional belum dihitung.

> Kode sumber tidak dipublikasikan. Semua data pada gambar adalah data demo fiktif.
