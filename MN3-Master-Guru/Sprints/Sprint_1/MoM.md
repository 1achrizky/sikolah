# MoM Sprint 1 — Master Guru (MN3)

> **Sprint path:** `MN3-Master-Guru/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul Master Guru untuk mengelola data induk guru.
2. Data induk digunakan bersama oleh modul terkait sesuai hak akses.
3. Admin Sekolah mengelola data administrasi sekolah.
4. Data harus terpisah antar-sekolah.

## Keputusan yang Sudah Dikonfirmasi

- Modul Master Guru termasuk cakupan aplikasi.
- README telah disetujui sebagai acuan.
- Backend menggunakan Go (ditetapkan pengguna).
- Detail library, database, dan stack frontend masih **Open**.

## Usulan yang Belum Disetujui

- Field minimum guru: nama lengkap, NIP, jenis kelamin, status.
- NIP unik per sekolah.
- Data guru dapat ditautkan ke satu akun pengguna.
- Penghapusan dilakukan dengan menonaktifkan data.
- Guru hanya dapat melihat data guru lain sesuai kebutuhan, tidak mengubahnya.
- Endpoint memakai query parameter untuk identifier (`id`, `schoolId`) sebagai pilot. Penerapan ke menu lain menunggu evaluasi pengguna.

## Pertanyaan Terbuka

1. Apa daftar field final untuk guru?
2. Apakah NIP wajib?
3. Apakah data guru memerlukan mata pelajaran?
4. Apakah guru dapat mengajar di lebih dari satu sekolah?
5. Apakah impor massal diperlukan?
6. Apakah foto/dokumen diperlukan?
7. Siapa saja yang boleh melihat dan mengubah data guru?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Tetapkan field final guru | Pemilik produk | Open |
| A-02 | Konfirmasi aturan NIP | Pemilik produk | Open |
| A-03 | Konfirmasi relasi guru dengan mata pelajaran | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
| A-05 | Evaluasi konvensi query parameter | Pengguna | Open |
