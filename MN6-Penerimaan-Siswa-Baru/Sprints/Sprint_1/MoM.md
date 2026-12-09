# MoM Sprint 1 — Penerimaan Siswa Baru (MN6)

> **Sprint path:** `MN6-Penerimaan-Siswa-Baru/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul Penerimaan Siswa Baru.
2. Modul mengelola proses pendaftaran dan penerimaan siswa baru.
3. Sekolah memiliki data dan pengaturan sendiri.
4. Data yang diterima harus dapat menjadi bagian dari data siswa.
5. Akses dibatasi berdasarkan peran dan sekolah.

## Keputusan yang Sudah Dikonfirmasi

- Modul Penerimaan Siswa Baru termasuk cakupan aplikasi.
- Data siswa dikelola pada modul Master Siswa.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Pendaftaran menggunakan halaman publik per sekolah berdasarkan slug.
- Formulir pendaftaran tidak memerlukan akun.
- Status pendaftaran: `submitted`, `under_review`, `accepted`, `rejected`, `waitlisted`, `converted`, `withdrawn`.
- Konversi hanya dapat dilakukan untuk pendaftar berstatus `accepted`.
- Konversi membuat data siswa dan menautkan `studentId` ke pendaftaran.
- Admin Sekolah dapat mengubah status dan menambahkan catatan keputusan.
- Data pendaftar tidak dapat diakses lintas sekolah.

## Pertanyaan Terbuka

1. Apakah pendaftar perlu akun?
2. Bagaimana cara pendaftar memeriksa status?
3. Apakah ada periode pendaftaran?
4. Apakah ada biaya dan dokumen wajib?
5. Apa kriteria seleksi?
6. Apakah ada pengumuman publik?
7. Bagaimana mencegah pendaftaran ganda dan spam?
8. Apakah kuota dan jalur penerimaan perlu didukung?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Konfirmasi alur pendaftaran publik | Pemilik produk | Open |
| A-02 | Konfirmasi status dan kriteria seleksi | Pemilik produk | Open |
| A-03 | Konfirmasi dokumen dan biaya | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
