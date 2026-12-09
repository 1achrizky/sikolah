# Sprint 1 — Absensi

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN5-Absensi](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 5 dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan pencatatan dan pemantauan kehadiran siswa, sehingga kehadiran dapat dicatat per sesi dan periode serta dilihat sesuai hak akses.

## Scope

- Pencatatan kehadiran siswa per sesi jadwal dan tanggal.
- Rekap kehadiran siswa per periode.
- Akses Guru untuk mencatat kehadiran pada jadwal yang menjadi tanggung jawabnya (**proposal**).
- Akses Siswa/Wali untuk melihat rekap kehadiran (**proposal**).
- Isolasi data kehadiran per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Absensi untuk mengelola dan memantau kehadiran siswa.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.

## Acceptance Criteria

- [ ] Guru dapat mencatat kehadiran siswa pada sesi yang relevan.
- [ ] Siswa/Wali dapat melihat rekap kehadiran sesuai hak akses.
- [ ] Kehadiran tidak dapat dicatat ganda untuk siswa, jadwal, dan tanggal yang sama.
- [ ] Rekap kehadiran dapat dilihat per periode.
- [ ] Data kehadiran dari sekolah lain tidak dapat diakses.

## Dependencies and Open Decisions

**Dependensi:** MN4-Jadwal (sesi jadwal), MN2-Master-Siswa (data siswa), MN1-Platform-Foundation (peran dan isolasi tenant).

**Dependensi yang belum tersedia (blocking):**

- Master kelas/rombel belum ada di README.
- Master mata pelajaran belum ada di README.
- Tahun ajaran/semester belum ada di README.

**Open questions:**

- Apakah absensi dicatat per mata pelajaran, per hari, atau per sesi?
- Siapa yang boleh mencatat dan mengoreksi kehadiran?
- Apakah status kehadiran mencakup hadir, tidak hadir, terlambat, sakit, dan izin?
- Berapa batas waktu koreksi kehadiran?
- Apakah status sakit/izin perlu dokumen pendukung?
- Apakah diperlukan notifikasi ke wali siswa? Belum disebut README.
- Apakah diperlukan integrasi perangkat absensi (RFID, QR, wajah)? Belum disebut README.

## Out of Scope

- Penyusunan jadwal pelajaran/kegiatan (menu MN4-Jadwal).
- Nilai dan rapor.
- Perhitungan poin pelanggaran/disiplin.
- Notifikasi otomatis ke wali.
- Integrasi perangkat absensi — belum diputuskan.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN5-Absensi/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
