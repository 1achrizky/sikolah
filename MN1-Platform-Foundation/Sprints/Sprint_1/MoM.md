# MoM Sprint 1 — Fondasi Platform Multi-School (MN1)

> **Sprint path:** `MN1-Platform-Foundation/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM/notulen yang tersedia saat sprint disusun. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README dan klarifikasi pengguna, agar jejak sumber tetap jelas.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Menjadi acuan utama pada GATE 1. |
| MoM/notulen sprint | Tidak tersedia | Tidak boleh dikarang atau diisi seolah-olah hasil rapat. |
| Klarifikasi pengguna 2026-11-09 | Terkonfirmasi | Gunakan README; bagi fondasi lalu modul; jumlah sprint berdasarkan scope; stack teknis ditandai terbuka. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Platform harus mendukung banyak sekolah dalam satu aplikasi.
2. Setiap sekolah harus memiliki data dan pengaturan yang terpisah.
3. Pengguna hanya boleh mengakses data sekolah sesuai keanggotaan dan hak akses.
4. Satu akun harus dapat digunakan untuk beberapa modul.
5. Sekolah dapat memilih modul atau paket yang digunakan.
6. Peran pengguna mencakup Super Admin, Admin Sekolah, Guru, Siswa, dan Wali Siswa.
7. Platform harus modular, terintegrasi, scalable, fleksibel, dan secure.

## Keputusan yang Sudah Dikonfirmasi

- README telah disetujui sebagai acuan.
- Pembagian sprint dimulai dari fondasi, lalu modul.
- Jumlah sprint ditentukan berdasarkan scope.
- Stack teknis belum ditentukan dan harus ditandai terbuka.

## Usulan yang Belum Disetujui

- Autentikasi menggunakan token.
- Base path API `/api/v1`.
- Login menggunakan email dan password.
- Satu akun dapat memiliki keanggotaan di beberapa sekolah, dengan pemilihan sekolah setelah login.
- Katalog modul dikelola Super Admin; pengaktifan modul per sekolah dilakukan Super Admin.
- Lima peran pada README digunakan sebagai peran tetap.
- Admin Sekolah tidak boleh membuat atau mengubah peran Super Admin.
- Modul yang tidak aktif harus ditolak oleh backend, bukan hanya disembunyikan di UI.

## Pertanyaan Terbuka

1. Mekanisme autentikasi final apa yang digunakan?
2. Apakah satu akun boleh terhubung ke beberapa sekolah?
3. Apakah peran dapat dikustomisasi?
4. Apakah Super Admin boleh mengakses data operasional sekolah?
5. Apakah Admin Sekolah boleh mengubah status sekolah?
6. Bagaimana model paket dan penagihan platform?
7. Apa stack, database, dan target deployment?
8. Apakah aplikasi berbasis web, mobile, atau keduanya?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Konfirmasi mekanisme autentikasi | Pemilik produk/teknis | Open |
| A-02 | Konfirmasi aturan keanggotaan multi-sekolah | Pemilik produk | Open |
| A-03 | Review proposal kontrak API sprint ini | Backend + Frontend | Open |
| A-04 | Tentukan stack teknis | Pemilik teknis | Open |
