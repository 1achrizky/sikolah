# Master Siswa (MN2)

- **Status:** Planned
- **Menu path:** `MN2-Master-Siswa`

## Purpose

Menyediakan data induk siswa yang terpusat, dapat dicari, dan dapat digunakan kembali oleh modul lain sesuai hak akses sekolah.

## Users and Roles

| Role | Can do |
|---|---|
| Admin Sekolah | Mengelola data siswa di sekolahnya |
| Guru | Melihat data siswa sesuai hak akses (belum diputuskan) |
| Siswa/Wali | Melihat data siswa terkait (belum diputuskan) |

## Features

| Feature | Description | Status |
|---|---|---|
| Daftar dan pencarian siswa | Daftar dengan pencarian, filter, dan pagination | Planned |
| CRUD siswa | Tambah, lihat detail, ubah, dan nonaktifkan data siswa | Planned |
| Validasi identitas | Validasi field wajib dan duplikasi NIS/NISN | Planned |
| Tautan akun | Menautkan data siswa ke akun pengguna sekolah (proposal) | Planned |
| Isolasi tenant | Data siswa hanya dapat diakses oleh anggota sekolah terkait | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Pengelolaan data induk siswa | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN2-1 | Apa daftar field final siswa? | Open |
| Q-MN2-2 | Apakah NIS/NISN wajib dan unik per sekolah? | Open |
| Q-MN2-3 | Apakah data siswa memerlukan kelas/rombel? | Open |
| Q-MN2-4 | Bagaimana relasi wali siswa dengan siswa? | Open |
| Q-MN2-5 | Apakah impor massal, foto, dan dokumen diperlukan? | Open |
| Q-MN2-6 | Apakah penghapusan memakai nonaktifkan atau hapus permanen? | Open |
| Q-MN2-7 | Siapa saja yang boleh melihat dan mengubah data siswa? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
