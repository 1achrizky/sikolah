# MoM Sprint 2 — Master Data Siswa dan Guru

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Proposal | Perlu review teknis. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul Master Siswa untuk mengelola data induk siswa.
2. Aplikasi memiliki modul Master Guru untuk mengelola data induk guru.
3. Data induk digunakan bersama oleh modul terkait sesuai hak akses.
4. Admin Sekolah mengelola data administrasi sekolah.
5. Data harus terpisah antar-sekolah.

## Keputusan yang Sudah Dikonfirmasi

- Modul Master Siswa dan Master Guru termasuk cakupan aplikasi.
- README telah disetujui sebagai acuan.
- Backend menggunakan Go (ditetapkan pengguna).
- Detail library, database, dan stack frontend masih **Open**.

## Usulan yang Belum Disetujui

- Field minimum siswa: nama lengkap, NIS, NISN, jenis kelamin, tanggal lahir, status.
- Field minimum guru: nama lengkap, NIP, jenis kelamin, status.
- NIS/NISN/NIP unik per sekolah.
- Data siswa/guru dapat ditautkan ke satu akun pengguna.
- Penghapusan dilakukan dengan menonaktifkan data.
- Guru hanya dapat melihat data siswa, tidak mengubahnya.
- Endpoint Sprint 2 memakai query parameter untuk identifier (`id`, `schoolId`) sebagai pilot. Penerapan ke sprint lain menunggu evaluasi pengguna.

## Pertanyaan Terbuka

1. Apa daftar field final untuk siswa dan guru?
2. Apakah NIS/NISN/NIP wajib?
3. Apakah data siswa memerlukan kelas/rombel?
4. Apakah data guru memerlukan mata pelajaran?
5. Bagaimana relasi wali siswa dengan siswa?
6. Apakah impor massal diperlukan?
7. Apakah foto/dokumen diperlukan?
8. Siapa saja yang boleh melihat dan mengubah data?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Tetapkan field final siswa dan guru | Pemilik produk | Open |
| A-02 | Konfirmasi aturan NIS/NISN/NIP | Pemilik produk | Open |
| A-03 | Konfirmasi relasi wali siswa | Pemilik produk | Open |
| A-04 | Review kontrak API Sprint 2 | Backend + Frontend | Open |
| A-05 | Evaluasi konvensi query parameter Sprint 2 | Pengguna | Open |
