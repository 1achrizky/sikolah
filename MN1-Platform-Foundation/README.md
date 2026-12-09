# Platform Foundation (MN1)

- **Status:** Planned
- **Menu path:** `MN1-Platform-Foundation`

## Purpose

Menyediakan fondasi platform agar banyak sekolah dapat menggunakan satu aplikasi secara terpisah, dengan satu akun untuk berbagai modul, pengelolaan pengguna dan peran, serta pembatasan akses berdasarkan sekolah.

## Users and Roles

| Role | Can do |
|---|---|
| Super Admin | Mengelola sekolah, katalog modul, aktivasi modul per sekolah, dan pengguna lintas sekolah |
| Admin Sekolah | Mengelola pengguna dan peran di sekolahnya |
| Semua pengguna | Login, logout, dan mengakses modul yang menjadi haknya |

## Features

| Feature | Description | Status |
|---|---|---|
| Autentikasi | Login, logout, dan pengambilan identitas sesi aktif | Planned |
| Manajemen sekolah | Super Admin membuat dan mengubah data sekolah | Planned |
| Katalog dan aktivasi modul | Super Admin mengelola katalog modul dan menentukan modul aktif per sekolah | Planned |
| Pengguna dan peran | Admin Sekolah mengelola pengguna sekolah dan penugasan peran | Planned |
| Navigasi berbasis akses | Menu dan modul tampil sesuai peran serta modul yang aktif | Planned |
| Isolasi tenant | Akses lintas sekolah ditolak oleh server, bukan hanya disembunyikan di UI | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Fondasi autentikasi, sekolah, katalog modul, pengguna, peran, dan isolasi tenant | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN1-1 | Mekanisme autentikasi final: token, session, atau lainnya? | Open |
| Q-MN1-2 | Apakah satu akun dapat menjadi anggota beberapa sekolah? | Open |
| Q-MN1-3 | Apakah peran dapat dikustomisasi per sekolah? | Open |
| Q-MN1-4 | Apakah Super Admin boleh membuka data operasional sekolah? | Open |
| Q-MN1-5 | Apakah Admin Sekolah boleh mengubah status sekolah? | Open |
| Q-MN1-6 | Model paket/layanan platform dan mekanisme penagihannya? | Open |
| Q-MN1-7 | Stack teknis, database, dan strategi deployment? | Open |
| Q-MN1-8 | Kanal aplikasi: web, mobile, atau keduanya? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
