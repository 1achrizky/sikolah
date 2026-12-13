# MoM Sprint 1 — Fondasi Platform Multi-School (MN1)

> **Sprint path:** `MN1-Platform-Foundation/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM/notulen yang tersedia saat sprint disusun. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README dan klarifikasi pengguna, agar jejak sumber tetap jelas.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Menjadi acuan utama pada GATE 1. |
| MoM/notulen sprint | Tidak tersedia | Tidak boleh dikarang atau diisi seolah-olah hasil rapat. |
| Klarifikasi pengguna 2026-11-09 | Terkonfirmasi | Gunakan README; bagi fondasi lalu modul; jumlah sprint berdasarkan scope; stack teknis ditandai terbuka. |
| Klarifikasi pengguna 2026-12-13 | Terkonfirmasi | Satu akun satu sekolah; email boleh sama dengan password berbeda; enam peran tetap termasuk `staf`; undangan aktivasi lewat email; Super Admin akses penuh; audit log masuk Sprint 1. |
| Kontrak API | Sudah ada | Mendeskripsikan implementasi backend, sebagian belum mengikuti keputusan 2026-12-13. |

## Kebutuhan yang Diturunkan dari README

1. Platform harus mendukung banyak sekolah dalam satu aplikasi.
2. Setiap sekolah harus memiliki data dan pengaturan yang terpisah.
3. Pengguna hanya boleh mengakses data sekolah sesuai keanggotaan dan hak akses.
4. Satu akun harus dapat digunakan untuk beberapa modul.
5. Sekolah dapat memilih modul atau paket yang digunakan.
6. Peran pengguna mencakup Super Admin, Admin Sekolah, Guru, Staf/TU, Siswa, dan Wali Siswa.
7. Platform harus modular, terintegrasi, scalable, fleksibel, dan secure.

## Keputusan yang Sudah Dikonfirmasi

- README telah disetujui sebagai acuan.
- Pembagian sprint dimulai dari fondasi, lalu modul.
- Jumlah sprint ditentukan berdasarkan scope.
- Stack teknis: Rust/Axum dan PostgreSQL 16 (terjawab oleh implementasi).
- Satu akun hanya terikat pada satu sekolah. Orang yang sama di sekolah berbeda
  memakai akun dan ID berbeda.
- Email boleh sama di sekolah berbeda, tetapi password setiap akun dengan
  email tersebut wajib berbeda.
- Login memakai email + password; kombinasi keduanya menentukan akun. Tidak ada
  kode sekolah saat login.
- Akun dibuat dari mastering data pegawai/wali dan diundang lewat email. Email
  undangan berisi tautan sekali pakai untuk menetapkan password sendiri; tidak
  ada password sementara yang dikirim lewat email. Pengecekan "password tidak
  boleh sama" dilakukan saat pemilik menetapkan password.
- Password minimal 10 karakter, mengandung huruf besar, huruf kecil, angka,
  dan karakter khusus.
- Lupa password memakai tautan reset yang dikirim lewat email. Tautan berbatas
  waktu dan sekali pakai; setiap akun dengan email sama menerima tautan
  terpisah.
- Pegawai non-guru (TU) memakai peran `staf`: dapat login dan mengakses modul
  sesuai penugasan, tanpa hak kelola pengguna.
- Enam peran tetap (`super_admin`, `admin_sekolah`, `guru`, `staf`, `siswa`,
  `wali_siswa`); kustomisasi peran tidak masuk Sprint 1.
- Admin Sekolah dapat mengirim ulang undangan, termasuk ke semua akun
  berstatus `invited` di sekolahnya.
- Wali murid yang belum punya email tetap dimaster, tetapi akun baru dibuat
  setelah email diisi.
- Super Admin adalah akun platform tanpa sekolah dan boleh mengakses penuh data
  operasional semua sekolah.
- Admin Sekolah **tidak boleh** mengubah status sekolah; server menolak `403`.
  Hanya Super Admin yang dapat mengubahnya karena status menentukan akses
  layanan sekolah terhadap pemilik aplikasi (Q-MN1-5).
- Audit log masuk Sprint 1: catat semua aksi ubah/hapus semua peran dan semua
  baca lintas sekolah oleh Super Admin. Baca biasa pengguna sekolah tidak
  dicatat.
- Admin Sekolah dapat melihat audit log sekolahnya lewat API; menunya
  disembunyikan sampai ada permintaan.

## Usulan Awal yang Digantikan

- ~~Autentikasi menggunakan token~~ → dikonfirmasi: bearer token opaque.
- ~~Satu akun dapat memiliki keanggotaan di beberapa sekolah, dengan pemilihan
  sekolah setelah login~~ → diganti: satu akun satu sekolah.
- ~~Login menggunakan email dan password~~ → dikonfirmasi: email + password,
  tanpa kode sekolah.
- ~~Email unik global~~ → diganti: email boleh sama, password wajib berbeda.
- ~~Katalog modul dikelola Super Admin~~ → tetap, tanpa perubahan.
- ~~Lima peran pada README digunakan sebagai peran tetap~~ → dikonfirmasi
  menjadi enam peran dengan tambahan `staf`.
- ~~Akun baru memakai password sementara~~ → diganti tautan undangan set
  password.
- ~~Admin Sekolah tidak boleh membuat atau mengubah peran Super Admin~~ → tetap.
- ~~Modul yang tidak aktif harus ditolak oleh backend~~ → tetap.

## Pertanyaan Terbuka

1. Bagaimana model paket dan penagihan platform (Q-MN1-6)?
2. Apakah aplikasi berbasis web, mobile, atau keduanya (Q-MN1-8)?
3. Penyedia pengiriman email dan alamat pengirim untuk undangan dan tautan
   reset (Q-MN1-9)?
4. Berapa masa berlaku token reset (usulan 60 menit, Q-MN1-10) dan token
   undangan (usulan 7 hari, Q-MN1-12)?
5. Apa saja hak akses peran `staf` pada tiap modul (Q-MN1-11)?
6. Berapa rate limit permintaan undangan/reset per email/IP (Q-MN1-13)?
7. Berapa masa retensi audit log, dan siapa yang boleh menghapusnya
   (Q-MN1-14)?
8. Bagaimana migrasi akun lama yang terlanjur multi-sekolah dan email global
   menjadi akun per sekolah dengan email boleh sama dan password berbeda
   (Q-MN1-15)?
9. Berapa batas impor massal pegawai/wali per proses (Q-MN1-16)?
10. Apakah verifikasi email dan MFA masuk lingkup (Q-MN1-17)?
11. Modul nonaktif ditolak dengan `403` atau `404` (Q-MN1-18)?
12. Apakah katalog modul hanya di-seed atau dapat dikelola lewat API
    (Q-MN1-19)?
13. Apakah guard admin terakhir juga berlaku untuk `PATCH status=inactive`
    (Q-MN1-20)?
14. Sumber hak Super Admin platform: `users.is_super_admin` atau penugasan
    peran (Q-MN1-21)?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Konfirmasi mekanisme autentikasi | Pemilik produk/teknis | Selesai — bearer token |
| A-02 | Konfirmasi aturan keanggotaan multi-sekolah | Pemilik produk | Selesai — satu akun satu sekolah |
| A-03 | Review proposal kontrak API sprint ini | Backend + Frontend | Open |
| A-04 | Tentukan stack teknis | Pemilik teknis | Selesai — Rust/Axum, PostgreSQL 16 |
| A-05 | Implementasikan login email + password, email boleh sama dengan password berbeda, dan peran `staf` | Backend | Open |
| A-06 | Implementasikan tabel dan endpoint audit log, menu Admin Sekolah disembunyikan | Backend + Frontend | Open |
| A-07 | Tentukan retensi audit log | Pemilik produk | Open |
| A-08 | Implementasikan validasi kebijakan password (min 10, huruf besar/kecil, angka, karakter khusus) | Backend + Frontend | Open |
| A-09 | Implementasikan undangan aktivasi: status `invited`, token, kirim/kirim ulang email, halaman set password | Backend + Frontend | Open |
| A-10 | Pilih penyedia email dan tentukan masa berlaku token undangan/reset | Pemilik teknis | Open |
| A-11 | Implementasikan lupa password: token reset, pengiriman email, halaman reset | Backend + Frontend | Open |
| A-12 | Tunda pembuatan akun wali sampai email tersedia; pastikan alur input email di MN2 | Backend + Frontend | Open |
| A-13 | Rinci hak akses `staf` per modul | Pemilik produk | Open |
