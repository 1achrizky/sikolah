# Assets (MN10)

- **Status:** Planned
- **Menu path:** `MN10-Assets`

## Purpose

Menyediakan pengelolaan data inventaris dan aset sekolah, sehingga sekolah dapat mencatat aset, kategori, lokasi, penanggung jawab, kondisi, dan riwayat perubahannya.

## Users and Roles

| Role | Can do |
|---|---|
| Admin Sekolah | Mengelola kategori, data aset, penugasan, dan kondisi aset |
| Guru | Melihat aset yang ditugaskan kepadanya (belum diputuskan) |

## Features

| Feature | Description | Status |
|---|---|---|
| Kategori aset | Mengelola kategori aset per sekolah | Planned |
| Data aset | Mencatat data aset dan kode aset | Planned |
| Pencarian aset | Pencarian, filter, dan pagination aset | Planned |
| Penugasan aset | Menugaskan dan mengembalikan aset (proposal) | Planned |
| Kondisi aset | Mencatat kondisi aset (proposal) | Planned |
| Riwayat aset | Riwayat penugasan dan perubahan kondisi (proposal) | Planned |
| Isolasi tenant | Aset hanya dapat diakses oleh anggota sekolah terkait | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Pengelolaan inventaris dan aset sekolah | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN10-1 | Apakah aset ditugaskan ke pengguna, lokasi, atau keduanya? | Open |
| Q-MN10-2 | Apakah master lokasi/ruang diperlukan? | Open |
| Q-MN10-3 | Apakah nilai perolehan dan penyusutan diperlukan? | Open |
| Q-MN10-4 | Apakah perawatan/servis diperlukan? | Open |
| Q-MN10-5 | Apakah pengadaan dan persetujuan diperlukan? | Open |
| Q-MN10-6 | Apakah QR/barcode diperlukan? | Open |
| Q-MN10-7 | Apakah Guru dapat melihat aset yang ditugaskan? | Open |
| Q-MN10-8 | Apakah aset rusak/hilang dihapus atau dihentikan? | Open |
| Q-MN10-9 | Apakah foto/dokumen diperlukan? | Open |
| Q-MN10-10 | Apakah ekspor laporan diperlukan? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
