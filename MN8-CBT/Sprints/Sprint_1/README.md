# Sprint 1 — CBT

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN8-CBT](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan penyelenggaraan ujian berbasis komputer, termasuk pengelolaan bank soal, pelaksanaan ujian oleh siswa, penyimpanan jawaban, dan penyajian hasil ujian.

## Scope

- Pengelolaan bank soal.
- Pengelolaan soal dan pilihan jawaban.
- Pembuatan dan publikasi ujian.
- Penugasan ujian ke kelas/siswa (**proposal**).
- Pelaksanaan ujian oleh siswa.
- Penyimpanan jawaban dan pengumpulan ujian.
- Penilaian otomatis untuk soal pilihan ganda (**proposal**).
- Penilaian manual untuk soal esai (**proposal**).
- Tampilan hasil ujian.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul CBT untuk menyelenggarakan ujian berbasis komputer.
- Modul CBT termasuk pengelolaan bank soal.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.

## Acceptance Criteria

- [ ] Guru/Admin dapat membuat bank soal dan ujian.
- [ ] Ujian yang dipublikasikan dapat diikuti siswa yang ditugaskan.
- [ ] Jawaban siswa tersimpan selama ujian dan dapat dikumpulkan.
- [ ] Soal pilihan ganda dinilai otomatis.
- [ ] Siswa tidak dapat melihat kunci jawaban sebelum ujian selesai.
- [ ] Hasil ujian dapat dilihat sesuai hak akses.

## Dependencies and Open Decisions

**Dependensi:** MN2-Master-Siswa dan MN3-Master-Guru (data master), MN4-Jadwal (jadwal dan kelas).

**Open questions:**

- Jenis soal apa yang didukung: pilihan ganda, esai, benar/salah, menjodohkan?
- Apakah ujian terikat pada jadwal dan mata pelajaran?
- Apakah siswa dapat mengulang ujian?
- Apakah waktu ujian dihitung di server?
- Apakah soal dan pilihan jawaban diacak?
- Apakah diperlukan pengawasan (proctoring), kunci browser, atau deteksi pindah tab?
- Bagaimana penilaian esai dan siapa yang menilai?
- Apakah hasil langsung ditampilkan atau menunggu publikasi?
- Apakah bobot soal berbeda-beda?
- Apakah diperlukan bank soal bersama antar-guru?
- Bagaimana penanganan koneksi terputus saat ujian?
- Apakah ujian dapat dijadwalkan tanpa master kelas/mapel?

## Out of Scope

- Pengawasan video/Proctoring.
- Deteksi plagiarisme.
- Ujian adaptif.
- Integrasi dengan aplikasi pihak ketiga.
- Analisis butir soal lanjutan.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN8-CBT/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
