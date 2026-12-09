# MoM Sprint 1 — Jadwal (MN4)

> **Sprint path:** `MN4-Jadwal/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Modul Jadwal mengelola jadwal pelajaran dan kegiatan sekolah.
2. Jadwal membutuhkan data siswa dan guru.
3. Data dan akses dibatasi per sekolah dan peran.

## Keputusan yang Sudah Dikonfirmasi

- Modul Jadwal termasuk cakupan aplikasi.
- Data siswa/guru berasal dari modul master data.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Jadwal pelajaran bersifat mingguan berulang dengan periode berlaku.
- Kegiatan sekolah menggunakan entitas jadwal dengan tipe `activity`.
- Bentrok jadwal guru/kelas ditolak saat penyimpanan.
- Admin Sekolah mengelola jadwal; Guru melihat jadwal yang menjadi tanggung jawabnya.

## Pertanyaan Terbuka

1. Di mana master kelas/rombel disimpan?
2. Di mana master mata pelajaran disimpan?
3. Apakah jadwal mingguan atau per tanggal?
4. Apakah kegiatan sekolah memakai struktur yang sama dengan pelajaran?
5. Apakah jadwal terikat pada ruang?
6. Siapa yang berwenang mengubah jadwal?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Putuskan master kelas/mapel/tahun ajaran | Pemilik produk | Blocking |
| A-02 | Konfirmasi model jadwal | Pemilik produk | Open |
| A-03 | Konfirmasi peran pengelola jadwal | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
