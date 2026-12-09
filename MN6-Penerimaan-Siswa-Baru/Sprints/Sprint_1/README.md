# Sprint 1 — Penerimaan Siswa Baru

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN6-Penerimaan-Siswa-Baru](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan proses pendaftaran dan penerimaan siswa baru per sekolah, mulai dari pengajuan pendaftaran, peninjauan oleh sekolah, keputusan penerimaan, hingga konversi calon siswa menjadi data siswa.

## Scope

- Halaman pendaftaran publik per sekolah.
- Pengajuan data calon siswa oleh pendaftar.
- Daftar dan detail pendaftar untuk Admin Sekolah.
- Peninjauan dan keputusan penerimaan.
- Konversi pendaftar yang diterima menjadi data siswa.
- Isolasi data pendaftar per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Penerimaan Siswa Baru.
- Modul mengelola proses pendaftaran dan penerimaan siswa baru.
- Data siswa merupakan data induk yang dapat digunakan modul lain.
- Setiap sekolah memiliki data dan pengaturan sendiri.

## Acceptance Criteria

- [ ] Pendaftar dapat mengirim formulir pendaftaran untuk sekolah yang dituju.
- [ ] Admin Sekolah dapat melihat dan meninjau pendaftar sekolahnya.
- [ ] Keputusan penerimaan tercatat dengan status yang jelas.
- [ ] Pendaftar yang diterima dapat dikonversi menjadi siswa tanpa input ulang seluruh data.
- [ ] Pendaftar tidak dapat mengakses data pendaftar lain.

## Dependencies and Open Decisions

**Dependensi:** MN1-Platform-Foundation (sekolah, slug, akses publik), MN2-Master-Siswa (data siswa).

**Open questions:**

- Apakah pendaftaran memerlukan akun atau cukup formulir publik?
- Bagaimana pendaftar memeriksa status pendaftarannya?
- Apakah ada periode pendaftaran (tanggal buka/tutup)?
- Apakah ada biaya pendaftaran?
- Dokumen apa yang wajib diunggah?
- Apa kriteria seleksi dan status keputusan yang digunakan?
- Apakah ada pengumuman hasil secara publik?
- Bagaimana menangani pendaftar ganda?
- Apakah pendaftaran perlu verifikasi email/telepon?
- Apakah kuota penerimaan per sekolah/jalur perlu didukung?

## Out of Scope

- Pembayaran biaya pendaftaran.
- Ujian seleksi masuk (CBT) — modul terpisah.
- Pengelolaan dokumen lanjutan dan verifikasi dokumen.
- Integrasi dengan sistem pemerintah.
- Notifikasi email/WhatsApp otomatis — belum disebut README.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN6-Penerimaan-Siswa-Baru/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
