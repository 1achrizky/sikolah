# Jadwal (MN4)

- **Status:** Planned
- **Menu path:** `MN4-Jadwal`

## Purpose

Menyediakan pengelolaan jadwal pelajaran dan kegiatan sekolah, sehingga jadwal dapat disusun, diubah, dan dipantau per kelas, guru, dan periode.

## Users and Roles

| Role | Can do |
|---|---|
| Admin Sekolah | Menyusun dan mengubah jadwal pelajaran/kegiatan |
| Guru | Melihat jadwal yang menjadi tanggung jawabnya |
| Siswa/Wali | Melihat jadwal sesuai hak akses (belum diputuskan) |

## Features

| Feature | Description | Status |
|---|---|---|
| Jadwal mingguan | Menampilkan jadwal pelajaran/kegiatan dalam tampilan mingguan | Planned |
| CRUD jadwal | Tambah, ubah, dan nonaktifkan jadwal | Planned |
| Deteksi bentrok | Mendeteksi bentrok jadwal guru/kelas sebelum disimpan (proposal) | Planned |
| Isolasi tenant | Jadwal hanya dapat diakses oleh anggota sekolah terkait | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Pengelolaan jadwal pelajaran dan kegiatan sekolah | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN4-1 | Di mana master kelas/rombel, mata pelajaran, dan tahun ajaran disimpan? | Open |
| Q-MN4-2 | Apakah jadwal mingguan berulang atau per tanggal? | Open |
| Q-MN4-3 | Apakah kegiatan sekolah memakai struktur jadwal yang sama dengan pelajaran? | Open |
| Q-MN4-4 | Apakah jadwal terikat pada ruang? | Open |
| Q-MN4-5 | Siapa yang berwenang mengubah jadwal? | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
