# Sprint 1 — eRaport

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN9-eRaport](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan pengelolaan nilai dan penyajian hasil belajar siswa dalam bentuk rapor digital, sehingga Guru dapat memasukkan nilai, sekolah dapat menghasilkan rapor, dan Siswa/Wali dapat melihat hasil belajar sesuai hak akses.

## Scope

- Pengelolaan komponen nilai (**proposal**).
- Input nilai siswa per mata pelajaran/periode.
- Rekap nilai.
- Pembuatan rapor siswa.
- Publikasi rapor.
- Tampilan rapor untuk Siswa/Wali.
- Isolasi data nilai dan rapor per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul eRaport untuk mengelola dan menyajikan hasil belajar siswa.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.
- Aplikasi terintegrasi antar-modul sesuai kebutuhan.

## Acceptance Criteria

- [ ] Guru dapat memasukkan nilai siswa.
- [ ] Sekolah dapat menghasilkan rapor dari data nilai yang tersedia.
- [ ] Rapor yang dipublikasikan dapat dilihat Siswa/Wali terkait.
- [ ] Siswa/Wali tidak dapat melihat nilai atau rapor siswa lain.
- [ ] Nilai dan rapor dari sekolah lain tidak dapat diakses.

## Dependencies and Open Decisions

**Dependensi:** MN2-Master-Siswa dan MN3-Master-Guru, MN4-Jadwal, MN8-CBT bila nilai CBT digunakan.

**Open questions:**

- Mata pelajaran, kelas/rombel, tahun ajaran, dan semester belum ada di master data.
- Apa komponen nilai yang digunakan (tugas, ulangan, UTS, UAS, praktik)?
- Bagaimana bobot setiap komponen?
- Skala nilai: 0–100, huruf, atau lainnya?
- Apakah nilai CBT otomatis masuk ke eRaport?
- Siapa yang berwenang memasukkan dan mengubah nilai?
- Apakah ada guru wali kelas dan tanda tangan?
- Apakah rapor perlu PDF/cetak?
- Kapan rapor boleh dipublikasikan?
- Apakah rapor yang sudah dipublikasikan boleh diubah?
- Apakah diperlukan peringkat kelas? Belum disebut README.
- Apakah nilai dapat diimpor?

## Out of Scope

- Peringkat sekolah/kelas — belum disebut README.
- Tanda tangan digital.
- Transkrip kelulusan.
- Analisis pembelajaran lanjutan.
- Impor nilai massal.
- Cetak/PDF — belum diputuskan.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN9-eRaport/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
