# Penerimaan Siswa Baru (MN6)

- **Status:** Planned
- **Menu path:** `MN6-Penerimaan-Siswa-Baru`

## Purpose

Menyediakan proses pendaftaran dan penerimaan siswa baru per sekolah, mulai dari pengajuan pendaftaran, peninjauan oleh sekolah, keputusan penerimaan, hingga konversi calon siswa menjadi data siswa.

## Users and Roles

| Role | Can do |
|---|---|
| Pendaftar | Mengirim formulir pendaftaran untuk sekolah yang dituju |
| Admin Sekolah | Melihat, meninjau, dan memutuskan pendaftar sekolahnya |
| Siswa | Tidak terlibat langsung pada proses pendaftaran |

## Features

| Feature | Description | Status |
|---|---|---|
| Halaman pendaftaran publik | Formulir pendaftaran per sekolah berdasarkan slug | Planned |
| Pengajuan pendaftaran | Pendaftar mengirim data calon siswa | Planned |
| Daftar dan detail pendaftar | Admin Sekolah melihat dan meninjau pendaftar | Planned |
| Keputusan penerimaan | Status dan catatan keputusan penerimaan | Planned |
| Konversi ke siswa | Pendaftar diterima dikonversi menjadi data siswa tanpa input ulang | Planned |
| Isolasi tenant | Data pendaftar tidak dapat diakses lintas sekolah | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Pendaftaran, seleksi, dan konversi calon siswa | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN6-1 | Apakah pendaftar perlu akun? | Open |
| Q-MN6-2 | Bagaimana pendaftar memeriksa status pendaftarannya? | Open |
| Q-MN6-3 | Apakah ada periode pendaftaran? | Open |
| Q-MN6-4 | Apakah ada biaya dan dokumen wajib? | Open |
| Q-MN6-5 | Apa kriteria seleksi dan status keputusan? | Open |
| Q-MN6-6 | Apakah ada pengumuman hasil secara publik? | Open |
| Q-MN6-7 | Bagaimana mencegah pendaftaran ganda dan spam? | Open |
| Q-MN6-8 | Apakah kuota dan jalur penerimaan perlu didukung? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
