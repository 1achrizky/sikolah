# Sprint 1 — Master Siswa

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN2-Master-Siswa](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan data induk siswa yang terpusat, dapat dicari, dan dapat digunakan kembali oleh modul lain sesuai hak akses sekolah.

## Scope

- Daftar, pencarian, filter, dan pagination data siswa.
- Tambah, lihat detail, ubah, dan nonaktifkan data siswa.
- Validasi data wajib dan duplikasi nomor identitas siswa.
- Penautan data siswa ke akun pengguna sekolah (**proposal**).
- Isolasi data siswa per sekolah pada seluruh endpoint.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Master Siswa untuk mengelola data induk siswa.
- Data siswa merupakan data induk yang dapat digunakan modul terkait.
- Akses data dibatasi berdasarkan peran dan keanggotaan sekolah.
- Admin Sekolah mengelola data dan aktivitas administrasi sekolah.

## Acceptance Criteria

- [ ] Admin Sekolah dapat mengelola data siswa di sekolahnya.
- [ ] Data siswa dari sekolah lain tidak dapat diakses.
- [ ] Pencarian dan filter membantu menemukan data tanpa memuat seluruh daftar.
- [ ] Data yang dinonaktifkan tidak muncul sebagai data aktif, tetapi jejaknya tetap tersimpan.
- [ ] Modul lain dapat merujuk data siswa melalui identifier yang stabil.

## Dependencies and Open Decisions

**Dependensi:** MN1-Platform-Foundation (autentikasi, peran, isolasi tenant).

**Open questions:**

- Field wajib dan opsional siswa belum ditentukan.
- Apakah NIS dan NISN wajib, unik, dan unik per sekolah atau global?
- Apakah data siswa perlu terhubung ke kelas/rombel? Master kelas belum ada di README.
- Apakah wali siswa dihubungkan ke satu atau banyak siswa?
- Apakah diperlukan impor massal? Belum disebut README.
- Apakah foto, dokumen, dan alamat diperlukan?
- Apakah penghapusan menggunakan nonaktifkan atau hapus permanen?
- Apakah Guru boleh melihat data siswa, atau hanya Admin Sekolah?

## Out of Scope

- Data guru (menu MN3-Master-Guru).
- Jadwal, absensi, nilai, dan ujian.
- Master kelas/rombel, mata pelajaran, dan tahun ajaran — belum diputuskan.
- Impor massal dan integrasi pihak ketiga.
- Manajemen akun wali siswa secara khusus.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN2-Master-Siswa/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
