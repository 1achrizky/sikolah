# MoM Sprint 1 — Absensi (MN5)

> **Sprint path:** `MN5-Absensi/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Modul Absensi mengelola dan memantau kehadiran siswa.
2. Absensi membutuhkan data siswa dan jadwal.
3. Data dan akses dibatasi per sekolah dan peran.

## Keputusan yang Sudah Dikonfirmasi

- Modul Absensi termasuk cakupan aplikasi.
- Data siswa/guru berasal dari modul master data.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Absensi dicatat per sesi jadwal dan tanggal.
- Status kehadiran: `present`, `absent`, `late`, `excused`.
- Guru mencatat absensi untuk jadwal yang ditugaskan kepadanya.
- Admin Sekolah dapat mengoreksi absensi.
- Siswa/Wali dapat melihat rekap kehadiran miliknya.

## Pertanyaan Terbuka

1. Apakah absensi per mata pelajaran atau per hari?
2. Siapa yang berwenang mengoreksi absensi dan sampai kapan?
3. Apakah status sakit/izin perlu dokumen pendukung?
4. Apakah Siswa/Wali boleh melihat rekap kehadiran?
5. Apakah diperlukan notifikasi ke wali?
6. Apakah integrasi perangkat absensi diperlukan?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Konfirmasi aturan absensi dan koreksi | Pemilik produk | Open |
| A-02 | Konfirmasi status kehadiran | Pemilik produk | Open |
| A-03 | Konfirmasi akses Siswa/Wali | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
