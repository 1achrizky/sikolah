# Sprint 1 — Fondasi Platform Multi-School

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN1-Platform-Foundation](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, 6, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan fondasi platform agar banyak sekolah dapat menggunakan satu aplikasi secara terpisah, dengan satu akun untuk berbagai modul, pengelolaan pengguna dan peran, serta pembatasan akses berdasarkan sekolah.

## Scope

- Autentikasi pengguna: login, logout, dan pengambilan identitas sesi aktif.
- Pengelolaan sekolah oleh Super Admin.
- Katalog modul dan pengaktifan modul per sekolah.
- Pengelolaan pengguna sekolah dan penugasan peran.
- Navigasi dan akses modul berdasarkan peran serta modul yang aktif.
- Isolasi data antar-sekolah pada seluruh endpoint sekolah.
- Halaman dasar untuk Super Admin dan Admin Sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Platform menggunakan konsep multi-sekolah; setiap sekolah memiliki lingkungan data dan pengaturan sendiri.
- Pengguna hanya dapat mengakses data sekolah sesuai keanggotaan dan hak akses.
- Satu akun digunakan untuk mengakses berbagai modul.
- Sekolah dapat menggunakan layanan berdasarkan paket atau modul yang dipilih.
- Peran yang disebut: Super Admin, Admin Sekolah, Guru, Siswa, Wali Siswa.
- Platform bersifat modular, terintegrasi, scalable, fleksibel, dan secure.

## Acceptance Criteria

- [ ] Super Admin dapat membuat sekolah dan menentukan modul yang aktif.
- [ ] Admin Sekolah dapat mengelola pengguna di sekolahnya.
- [ ] Pengguna dapat login dan hanya melihat modul yang menjadi haknya.
- [ ] Permintaan ke data sekolah lain ditolak oleh server, bukan hanya disembunyikan di UI.
- [ ] Tidak ada modul bisnis (siswa, guru, SPP, CBT, dan seterusnya) yang diimplementasikan pada sprint ini.

## Dependencies and Open Decisions

**Dependensi:** Tidak ada sprint sebelumnya.

**Open questions:**

- Mekanisme autentikasi final: token, session, atau lainnya. Kontrak saat ini memakai token sebagai proposal.
- Apakah satu akun dapat menjadi anggota beberapa sekolah?
- Apakah peran dapat dikustomisasi per sekolah, atau hanya lima peran yang disebut README?
- Apakah Super Admin boleh membuka data operasional sekolah? Jika ya, dalam kondisi apa?
- Apakah Admin Sekolah boleh mengubah status sekolah atau hanya profil sekolah?
- Model paket/layanan platform dan mekanisme penagihannya belum dijelaskan.
- Stack teknis, database, dan strategi deployment belum ditentukan.

## Out of Scope

- Seluruh modul bisnis: Master Siswa, Master Guru, Jadwal, Absensi, CBT, SPP, Penerimaan Siswa Baru, eRaport, Assets.
- Penagihan paket platform.
- Reset password, verifikasi email, dan MFA — belum disebut README dan belum diputuskan.
- Audit trail dan kebijakan retensi data — belum diputuskan.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN1-Platform-Foundation/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
