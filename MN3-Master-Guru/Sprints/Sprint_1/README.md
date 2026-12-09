# Sprint 1 — Master Guru

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN3-Master-Guru](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan data induk guru yang terpusat, dapat dicari, dan dapat digunakan kembali oleh modul lain sesuai hak akses sekolah.

## Scope

- Daftar, pencarian, filter, dan pagination data guru.
- Tambah, lihat detail, ubah, dan nonaktifkan data guru.
- Validasi data wajib dan duplikasi nomor identitas guru.
- Penautan data guru ke akun pengguna sekolah (**proposal**).
- Isolasi data guru per sekolah pada seluruh endpoint.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Master Guru untuk mengelola data induk guru.
- Data guru merupakan data induk yang dapat digunakan modul terkait.
- Akses data dibatasi berdasarkan peran dan keanggotaan sekolah.
- Admin Sekolah mengelola data dan aktivitas administrasi sekolah.

## Acceptance Criteria

- [ ] Admin Sekolah dapat mengelola data guru di sekolahnya.
- [ ] Data guru dari sekolah lain tidak dapat diakses.
- [ ] Pencarian dan filter membantu menemukan data tanpa memuat seluruh daftar.
- [ ] Data yang dinonaktifkan tidak muncul sebagai data aktif, tetapi jejaknya tetap tersimpan.
- [ ] Modul lain dapat merujuk data guru melalui identifier yang stabil.

## Dependencies and Open Decisions

**Dependensi:** MN1-Platform-Foundation (autentikasi, peran, isolasi tenant).

**Open questions:**

- Field wajib dan opsional guru belum ditentukan.
- Apakah NIP wajib, unik, dan unik per sekolah atau global?
- Apakah data guru perlu terhubung ke mata pelajaran? Master mata pelajaran belum ada di README.
- Apakah guru dapat mengajar lebih dari satu sekolah?
- Apakah diperlukan impor massal? Belum disebut README.
- Apakah foto, dokumen, dan alamat diperlukan?
- Apakah penghapusan menggunakan nonaktifkan atau hapus permanen?
- Apakah Guru boleh melihat data guru lain, atau hanya Admin Sekolah?

## Out of Scope

- Data siswa (menu MN2-Master-Siswa).
- Jadwal, absensi, nilai, dan ujian.
- Master mata pelajaran dan tahun ajaran — belum diputuskan.
- Impor massal dan integrasi pihak ketiga.
- Penggajian dan pembayaran honor guru.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN3-Master-Guru/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
