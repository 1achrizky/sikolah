# Master Guru (MN3)

- **Status:** Planned
- **Menu path:** `MN3-Master-Guru`

## Purpose

Menyediakan data induk guru yang terpusat, dapat dicari, dan dapat digunakan kembali oleh modul lain sesuai hak akses sekolah.

## Users and Roles

| Role | Can do |
|---|---|
| Admin Sekolah | Mengelola data guru di sekolahnya |
| Guru | Melihat data guru sesuai hak akses (belum diputuskan) |

## Features

| Feature | Description | Status |
|---|---|---|
| Daftar dan pencarian guru | Daftar dengan pencarian, filter, dan pagination | Planned |
| CRUD guru | Tambah, lihat detail, ubah, dan nonaktifkan data guru | Planned |
| Validasi identitas | Validasi field wajib dan duplikasi NIP | Planned |
| Tautan akun | Menautkan data guru ke akun pengguna sekolah (proposal) | Planned |
| Isolasi tenant | Data guru hanya dapat diakses oleh anggota sekolah terkait | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Pengelolaan data induk guru | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN3-1 | Apa daftar field final guru? | Open |
| Q-MN3-2 | Apakah NIP wajib dan unik per sekolah? | Open |
| Q-MN3-3 | Apakah data guru memerlukan mata pelajaran? | Open |
| Q-MN3-4 | Apakah guru dapat mengajar di lebih dari satu sekolah? | Open |
| Q-MN3-5 | Apakah impor massal, foto, dan dokumen diperlukan? | Open |
| Q-MN3-6 | Apakah penghapusan memakai nonaktifkan atau hapus permanen? | Open |
| Q-MN3-7 | Siapa saja yang boleh melihat dan mengubah data guru? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
