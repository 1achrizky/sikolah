# Platform Foundation (MN1)

- **Status:** Planned
- **Menu path:** `MN1-Platform-Foundation`

## Purpose

Menyediakan fondasi platform agar banyak sekolah dapat menggunakan satu aplikasi secara terpisah, dengan satu akun untuk berbagai modul, pengelolaan pengguna dan peran, serta pembatasan akses berdasarkan sekolah.

## Users and Roles

| Role | Can do |
|---|---|
| Super Admin | Akun platform tanpa sekolah: mengelola sekolah, katalog modul, aktivasi modul per sekolah, pengguna lintas sekolah, dan mengakses penuh data operasional sekolah |
| Admin Sekolah | Mengelola pengguna dan peran di sekolahnya |
| Guru | Mengakses informasi dan fitur yang berkaitan dengan kegiatan mengajar |
| Staf/TU | Pegawai non-guru; mengakses modul sesuai penugasan, tanpa hak kelola pengguna |
| Siswa | Mengakses informasi akademik dan layanan yang disediakan sekolah |
| Wali Siswa | Mengakses informasi siswa, pembayaran, dan layanan terkait |
| Semua pengguna | Login, logout, dan mengakses modul yang menjadi haknya |

Satu akun hanya terikat pada **satu sekolah**. Orang yang sama di sekolah
berbeda memiliki akun dan ID berbeda. Super Admin adalah satu-satunya akun
platform tanpa keanggotaan sekolah.

## Features

| Feature | Description | Status |
|---|---|---|
| Autentikasi | Login (email + password), aktivasi akun lewat tautan undangan, ganti password, lupa password lewat email, logout, dan pengambilan identitas sesi aktif | Planned |
| Manajemen sekolah | Super Admin membuat dan mengubah data sekolah | Planned |
| Katalog dan aktivasi modul | Super Admin mengelola katalog modul dan menentukan modul aktif per sekolah | Planned |
| Pengguna dan peran | Admin Sekolah mengelola pengguna sekolah dan penugasan peran | Planned |
| Navigasi berbasis akses | Menu dan modul tampil sesuai peran serta modul yang aktif | Planned |
| Isolasi tenant | Akses lintas sekolah ditolak oleh server, bukan hanya disembunyikan di UI | Planned |
| Audit log | Mencatat aksi ubah/hapus semua peran dan baca lintas sekolah oleh Super Admin | Planned |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Fondasi autentikasi (login email + password, undangan akun), sekolah, katalog modul, pengguna, peran (termasuk `staf`), isolasi tenant, dan audit log | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Keputusan | Status |
|---|---|---|---|
| Q-MN1-1 | Mekanisme autentikasi final: token, session, atau lainnya? | Bearer token opaque, hash di DB | Terjawab |
| Q-MN1-2 | Apakah satu akun dapat menjadi anggota beberapa sekolah? | Tidak; satu akun satu sekolah, email boleh sama dengan password berbeda | Terjawab |
| Q-MN1-3 | Apakah peran dapat dikustomisasi per sekolah? | Tidak; enam peran tetap, termasuk `staf` | Terjawab |
| Q-MN1-4 | Apakah Super Admin boleh membuka data operasional sekolah? | Boleh penuh, tercatat di audit log | Terjawab |
| Q-MN1-5 | Apakah Admin Sekolah boleh mengubah status sekolah? | Tidak; hanya Super Admin, karena status menentukan akses layanan sekolah terhadap pemilik aplikasi | Terjawab |
| Q-MN1-6 | Model paket/layanan platform dan mekanisme penagihannya? | — | Open |
| Q-MN1-7 | Stack teknis, database, dan strategi deployment? | Rust/Axum, PostgreSQL 16 | Terjawab |
| Q-MN1-8 | Kanal aplikasi: web, mobile, atau keduanya? | — | Open |
| Q-MN1-9 | Penyedia pengiriman email untuk undangan dan reset password? | — | Open |
| Q-MN1-10 | Masa berlaku token reset password? | Usulan 60 menit | Perlu konfirmasi |
| Q-MN1-11 | Hak akses `staf` per modul? | Mengikuti penugasan; rincian per modul belum ada | Open |
| Q-MN1-12 | Masa berlaku token undangan aktivasi akun? | Usulan 7 hari; kirim ulang membatalkan token lama | Perlu konfirmasi |
| Q-MN1-13 | Rate limit permintaan undangan/reset per email/IP? | — | Open |
| Q-MN1-14 | Berapa masa retensi audit log dan siapa yang boleh menghapusnya? | — | Open |
| Q-MN1-15 | Bagaimana migrasi akun lama yang multi-sekolah dan beremail global unik? | — | Open |
| Q-MN1-16 | Berapa batas impor massal pegawai/wali per proses? | — | Open |
| Q-MN1-17 | Apakah verifikasi email dan MFA masuk lingkup? | — | Open |
| Q-MN1-18 | Modul nonaktif ditolak dengan `403` atau `404`? | — | Open |
| Q-MN1-19 | Apakah katalog modul hanya di-seed atau dapat dikelola lewat API? | — | Open |
| Q-MN1-20 | Apakah guard admin terakhir juga berlaku untuk `PATCH status=inactive`? | — | Open |
| Q-MN1-21 | Sumber hak Super Admin platform: `users.is_super_admin` atau penugasan peran? | — | Open |

Keputusan tambahan 2026-12-13:

- Login memakai email + password. Email yang sama boleh dipakai di sekolah
  berbeda, tetapi password setiap akun dengan email tersebut **wajib berbeda**;
  kombinasi email + password menentukan akun.
- Akun dibuat dari mastering data (pegawai/wali) dan diundang lewat email.
  Email undangan berisi tautan sekali pakai untuk menetapkan password sendiri;
  tidak ada password sementara yang dikirim lewat email.
- Admin Sekolah dapat mengirim/mengirim ulang undangan ke semua akun berstatus
  `invited` di sekolahnya.
- Wali murid yang belum punya email tetap dimaster di modul siswa, tetapi belum
  dibuatkan akun sampai email diisi.
- Audit log: catat semua aksi ubah/hapus semua peran, dan semua baca lintas
  sekolah oleh Super Admin. Baca biasa pengguna sekolah tidak dicatat.
- Admin Sekolah dapat melihat log akses sekolahnya; menu disembunyikan sampai
  ada permintaan.
- Password minimal 10 karakter, mengandung huruf besar, huruf kecil, angka,
  dan karakter khusus.
- Lupa password: pengguna meminta reset lewat email; sistem mengirim tautan
  berbatas waktu untuk menetapkan password baru. Setiap akun dengan email sama
  menerima tautan terpisah karena password tiap akun berbeda.

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../README.md)) | New Project | Sprint_1 |
