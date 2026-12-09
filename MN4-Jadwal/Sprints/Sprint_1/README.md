# Sprint 1 — Jadwal

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN4-Jadwal](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 5 dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan pengelolaan jadwal pelajaran dan kegiatan sekolah, sehingga jadwal dapat disusun, diubah, dan dipantau per kelas, guru, dan periode.

## Scope

- Daftar dan tampilan jadwal mingguan.
- Tambah, ubah, dan nonaktifkan jadwal pelajaran/kegiatan.
- Deteksi bentrok jadwal guru/kelas (**proposal**).
- Isolasi data jadwal per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Jadwal untuk mengelola jadwal pelajaran dan kegiatan sekolah.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.

## Acceptance Criteria

- [ ] Admin Sekolah dapat menyusun jadwal pelajaran dan kegiatan.
- [ ] Jadwal dapat diubah dan dinonaktifkan tanpa menghapus jejak data.
- [ ] Bentrok jadwal terdeteksi sebelum disimpan.
- [ ] Jadwal dari sekolah lain tidak dapat diakses.

## Dependencies and Open Decisions

**Dependensi:** MN2-Master-Siswa dan MN3-Master-Guru (data master), MN1-Platform-Foundation (peran dan isolasi tenant).

**Dependensi yang belum tersedia (blocking):**

- Master kelas/rombel belum ada di README.
- Master mata pelajaran belum ada di README.
- Tahun ajaran/semester belum ada di README.
- Kalender hari libur dan hari efektif belum ada.

**Open questions:**

- Apakah jadwal bersifat mingguan berulang atau per tanggal?
- Apakah kegiatan sekolah menggunakan struktur jadwal yang sama dengan pelajaran?
- Siapa yang boleh membuat, mengubah, dan menonaktifkan jadwal?
- Apakah jadwal terikat pada guru pengampu dan ruang?
- Apakah diperlukan notifikasi perubahan jadwal? Belum disebut README.

## Out of Scope

- Pencatatan dan rekap kehadiran (menu MN5-Absensi).
- Nilai dan rapor.
- Kalender akademik lengkap — belum diputuskan.
- Integrasi kalender eksternal.
- Notifikasi otomatis ke wali.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN4-Jadwal/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
