# Fondasi Platform Multi-School

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui dan klarifikasi pengguna pada 2026-11-09.
> **Increment:** Sprint 1
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 4, 5, 6, dan 7.

## Objective

Menyediakan fondasi platform agar banyak sekolah dapat menggunakan satu aplikasi secara terpisah, dengan satu akun untuk berbagai modul, pengelolaan pengguna dan peran, serta pembatasan akses berdasarkan sekolah.

## Scope

- Autentikasi pengguna: login, logout, dan pengambilan identitas sesi aktif.
- Pengelolaan sekolah oleh Super Admin.
- Katalog modul dan pengaktifan modul per sekolah.
- Pengelolaan pengguna sekolah dan penugasan peran.
- Navigasi dan akses modul berdasarkan peran serta modul yang aktif.
- Isolasi data antar-sekolah pada seluruh endpoint sekolah.
- Halaman dasar untuk Super Admin dan Admin Sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Platform menggunakan konsep multi-sekolah; setiap sekolah memiliki lingkungan data dan pengaturan sendiri.
- Pengguna hanya dapat mengakses data sekolah sesuai keanggotaan dan hak akses.
- Satu akun digunakan untuk mengakses berbagai modul.
- Sekolah dapat menggunakan layanan berdasarkan paket atau modul yang dipilih.
- Peran yang disebut: Super Admin, Admin Sekolah, Guru, Siswa, Wali Siswa.
- Platform bersifat modular, terintegrasi, scalable, fleksibel, dan secure.

## Expected Outcome

- Super Admin dapat membuat sekolah dan menentukan modul yang aktif.
- Admin Sekolah dapat mengelola pengguna di sekolahnya.
- Pengguna dapat login dan hanya melihat modul yang menjadi haknya.
- Permintaan ke data sekolah lain ditolak oleh server, bukan hanya disembunyikan di UI.
- Tidak ada modul bisnis (siswa, guru, SPP, CBT, dan seterusnya) yang diimplementasikan pada sprint ini.

## Dependencies and Open Questions

**Dependensi:** tidak ada sprint sebelumnya.

**Open questions:**

- Mekanisme autentikasi final: token, session, atau lainnya. Kontrak saat ini memakai token sebagai proposal.
- Apakah satu akun dapat menjadi anggota beberapa sekolah?
- Apakah peran dapat dikustomisasi per sekolah, atau hanya lima peran yang disebut README?
- Apakah Super Admin boleh membuka data operasional sekolah? Jika ya, dalam kondisi apa?
- Apakah Admin Sekolah boleh mengubah status sekolah atau hanya profil sekolah?
- Model paket/layanan platform dan mekanisme penagihannya belum dijelaskan.
- Stack teknis, database, dan strategi deployment belum ditentukan.

## Out of Scope

- Seluruh modul bisnis: Master Siswa, Master Guru, Jadwal, Absensi, CBT, SPP, Penerimaan Siswa Baru, eRaport, Assets.
- Penagihan paket platform.
- Reset password, verifikasi email, dan MFA — belum disebut README dan belum diputuskan.
- Audit trail dan kebijakan retensi data — belum diputuskan.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
