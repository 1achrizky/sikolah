# SPP (MN7)

- **Status:** Planned
- **Menu path:** `MN7-SPP`

## Purpose

Menyediakan pengelolaan tagihan dan pembayaran sekolah per siswa, sehingga Admin Sekolah dapat memantau kewajiban, pembayaran, dan tunggakan, sementara Siswa/Wali dapat melihat tagihan dan riwayat pembayaran.

## Users and Roles

| Role | Can do |
|---|---|
| Admin Sekolah | Membuat tagihan, mencatat pembayaran, dan melihat tunggakan |
| Siswa/Wali | Melihat tagihan dan riwayat pembayaran miliknya (proposal) |

## Features

| Feature | Description | Status |
|---|---|---|
| Tagihan | Daftar dan detail tagihan siswa | Planned |
| Pembuatan tagihan | Membuat dan mengubah tagihan (proposal) | Planned |
| Pencatatan pembayaran | Mencatat pembayaran dan menghitung status tagihan | Planned |
| Tunggakan | Menampilkan daftar tunggakan per siswa/periode | Planned |
| Tampilan Siswa/Wali | Tagihan dan riwayat pembayaran milik siswa (proposal) | Planned |
| Isolasi tenant | Data keuangan hanya dapat diakses oleh anggota sekolah terkait | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Pengelolaan tagihan dan pembayaran sekolah | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN7-1 | Skema tagihan: bulanan, tahunan, sekali bayar, atau kombinasi? | Open |
| Q-MN7-2 | Apakah tagihan dibuat manual atau otomatis? | Open |
| Q-MN7-3 | Apakah payment gateway diperlukan? | Open |
| Q-MN7-4 | Apakah pembayaran sebagian dan kelebihan bayar diperbolehkan? | Open |
| Q-MN7-5 | Apakah ada diskon/beasiswa/denda? | Open |
| Q-MN7-6 | Apakah kuitansi diperlukan? | Open |
| Q-MN7-7 | Apakah pengingat otomatis diperlukan? | Open |
| Q-MN7-8 | Siapa yang boleh mengubah atau membatalkan pembayaran? | Open |
| Q-MN7-9 | Apakah audit trail transaksi keuangan diperlukan? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
