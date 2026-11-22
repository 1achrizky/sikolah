# MoM Sprint 3 — Jadwal dan Absensi

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Proposal | Bergantung pada master kelas/mapel yang belum ada. |

## Kebutuhan yang Diturunkan dari README

1. Modul Jadwal mengelola jadwal pelajaran dan kegiatan sekolah.
2. Modul Absensi mengelola dan memantau kehadiran siswa.
3. Jadwal dan absensi membutuhkan data siswa dan guru.
4. Data dan akses dibatasi per sekolah dan peran.

## Keputusan yang Sudah Dikonfirmasi

- Modul Jadwal dan Absensi termasuk cakupan aplikasi.
- Data siswa/guru berasal dari modul master data.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Jadwal pelajaran bersifat mingguan berulang dengan periode berlaku.
- Kegiatan sekolah menggunakan entitas jadwal dengan tipe `activity`.
- Absensi dicatat per sesi jadwal dan tanggal.
- Status kehadiran: `present`, `absent`, `late`, `excused`.
- Guru mencatat absensi untuk jadwal yang ditugaskan kepadanya.
- Admin Sekolah dapat mengoreksi absensi.
- Bentrok jadwal guru/kelas ditolak saat penyimpanan.

## Pertanyaan Terbuka

1. Di mana master kelas/rombel disimpan?
2. Di mana master mata pelajaran disimpan?
3. Apakah jadwal mingguan atau per tanggal?
4. Apakah absensi per mata pelajaran atau per hari?
5. Siapa yang berwenang mengoreksi absensi dan sampai kapan?
6. Apakah status sakit/izin perlu dokumen pendukung?
7. Apakah Siswa/Wali boleh melihat rekap kehadiran?
8. Apakah kegiatan sekolah memakai struktur yang sama dengan pelajaran?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Putuskan master kelas/mapel/tahun ajaran | Pemilik produk | Blocking |
| A-02 | Konfirmasi model jadwal | Pemilik produk | Open |
| A-03 | Konfirmasi aturan absensi dan koreksi | Pemilik produk | Open |
| A-04 | Review kontrak API Sprint 3 | Backend + Frontend | Open |
