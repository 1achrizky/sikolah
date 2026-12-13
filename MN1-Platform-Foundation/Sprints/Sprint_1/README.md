# Sprint 1 — Fondasi Platform Multi-School

> **Status:** Planned — proposal awal; keputusan produk dikonfirmasi 2026-12-13, belum ada notulen rapat.
> **Sprint:** 1
> **Menu:** [MN1-Platform-Foundation](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, 6, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan fondasi platform agar banyak sekolah dapat menggunakan satu aplikasi secara terpisah, dengan satu akun untuk berbagai modul, pengelolaan pengguna dan peran, serta pembatasan akses berdasarkan sekolah.

## Scope

- Autentikasi pengguna: login (email + password), aktivasi akun lewat tautan undangan, ganti password, lupa password lewat email, logout, dan pengambilan identitas sesi aktif.
- Kebijakan password: minimal 10 karakter, huruf besar, huruf kecil, angka, dan karakter khusus.
- Satu akun terikat pada satu sekolah; email boleh sama di sekolah berbeda dengan password wajib berbeda.
- Pengelolaan sekolah oleh Super Admin.
- Katalog modul dan pengaktifan modul per sekolah.
- Pengelolaan pengguna sekolah dan penugasan peran (enam peran tetap, termasuk `staf`).
- Undangan akun: kirim dan kirim ulang email undangan ke akun berstatus `invited`.
- Navigasi dan akses modul berdasarkan peran serta modul yang aktif.
- Isolasi data antar-sekolah pada seluruh endpoint sekolah.
- Audit log untuk aksi ubah/hapus dan baca lintas sekolah oleh Super Admin.
- Halaman dasar untuk Super Admin dan Admin Sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Platform menggunakan konsep multi-sekolah; setiap sekolah memiliki lingkungan data dan pengaturan sendiri.
- Pengguna hanya dapat mengakses data sekolah sesuai keanggotaan dan hak akses.
- Satu akun digunakan untuk mengakses berbagai modul **dalam satu sekolah**.
- Sekolah dapat menggunakan layanan berdasarkan paket atau modul yang dipilih.
- Peran yang disebut: Super Admin, Admin Sekolah, Guru, Staf/TU, Siswa, Wali Siswa.
- Platform bersifat modular, terintegrasi, scalable, fleksibel, dan secure.

Keputusan klarifikasi pengguna **2026-12-13**:

- **Satu akun satu sekolah.** Orang yang sama di sekolah berbeda memakai akun
  dan ID berbeda. Tidak ada pemilih sekolah setelah login.
- **Email boleh sama, password wajib beda.** Email yang sama boleh dipakai di
  sekolah berbeda, tetapi password setiap akun dengan email tersebut harus
  berbeda. Login memakai email + password; kombinasi itulah yang menentukan
  akun.
- **Password ditetapkan pemilik lewat undangan.** Akun dibuat dari mastering
  data, lalu pemilik menerima email berisi tautan sekali pakai untuk menetapkan
  password sendiri. Tidak ada password sementara yang dikirim lewat email.
  Pengecekan "tidak boleh sama dengan akun lain beremail sama" dilakukan saat
  pemilik menetapkan password.
- **Peran `staf`.** Pegawai non-guru (TU dan sejenisnya) memakai peran `staf`.
  Mereka dapat login dan mengakses modul sesuai penugasan, tetapi tidak punya
  hak kelola pengguna atau peran.
- **Wali tanpa email.** Data wali tetap dimaster, tetapi akun baru dibuat dan
  diundang setelah email tersedia. Tidak ada akun tanpa identitas login.
- **Kebijakan password:** minimal 10 karakter, mengandung huruf besar, huruf
  kecil, angka, dan karakter khusus. Berlaku saat aktivasi undangan, ganti
  password, dan reset.
- **Lupa password lewat email:** pengguna meminta tautan reset; sistem
  mengirim email berbatas waktu. Karena satu email dapat memiliki beberapa
  akun, setiap akun menerima tautan reset terpisah.
- **Super Admin** adalah akun platform tanpa keanggotaan sekolah dan boleh
  mengakses penuh data operasional semua sekolah.
- **Enam peran tetap**: `super_admin`, `admin_sekolah`, `guru`, `staf`,
  `siswa`, `wali_siswa`; kustomisasi peran tidak masuk Sprint 1.
- **Audit log masuk Sprint 1**: catat semua aksi ubah/hapus semua peran dan
  semua baca lintas sekolah oleh Super Admin. Baca biasa pengguna sekolah tidak
  dicatat. Admin Sekolah dapat melihat log akses sekolahnya, tetapi menunya
  disembunyikan sampai ada permintaan.
- Admin Sekolah **tidak boleh** mengubah status sekolah; server menolak `403`.
  Status sekolah hanya dapat diubah Super Admin karena menentukan akses
  layanan sekolah terhadap pemilik aplikasi (Q-MN1-5).

## Acceptance Criteria

- [ ] Super Admin dapat membuat sekolah dan menentukan modul yang aktif.
- [ ] Admin Sekolah tidak dapat mengubah status sekolah; server menolak `403`.
- [ ] Super Admin dapat mengakses data operasional sekolah mana pun, dan setiap baca lintas sekolah tercatat di audit log.
- [ ] Admin Sekolah dapat membuat akun dari data pegawai/wali dan mengirim undangan ke email terdaftar.
- [ ] Admin Sekolah dapat mengirim ulang undangan ke semua akun berstatus `invited` di sekolahnya.
- [ ] Pemilik akun menetapkan password sendiri lewat tautan undangan; password tidak dikirim lewat email.
- [ ] Tautan undangan berlaku terbatas, sekali pakai, dan akun baru dapat login setelah aktivasi.
- [ ] Wali murid tanpa email tidak dibuatkan akun sampai email diisi.
- [ ] Peran `staf` dapat login dan mengakses modul sesuai penugasan tanpa hak kelola pengguna.
- [ ] Pengguna dapat login dengan email + password, lalu hanya melihat modul yang menjadi haknya.
- [ ] Satu akun hanya memiliki satu sekolah; email yang sama dapat dipakai di sekolah berbeda dengan password berbeda.
- [ ] Password baru memenuhi kebijakan minimal 10 karakter, huruf besar, huruf kecil, angka, dan karakter khusus.
- [ ] Pengguna dapat meminta tautan reset password lewat email dan menetapkan password baru dari tautan tersebut.
- [ ] Tautan reset berlaku terbatas, sekali pakai, dan semua sesi lama dicabut setelah password berubah.
- [ ] Permintaan ke data sekolah lain ditolak oleh server, bukan hanya disembunyikan di UI.
- [ ] Aksi ubah/hapus dan baca lintas sekolah oleh Super Admin tercatat di audit log.
- [ ] Admin Sekolah dapat membaca audit log sekolahnya lewat API, meskipun menunya disembunyikan.
- [ ] Tidak ada modul bisnis (siswa, guru, SPP, CBT, dan seterusnya) yang diimplementasikan pada sprint ini.

## Dependencies and Open Decisions

**Dependensi:** Tidak ada sprint sebelumnya.

**Open questions:**

- Model paket/layanan platform dan mekanisme penagihannya belum dijelaskan (Q-MN1-6).
- Kanal aplikasi: web, mobile, atau keduanya (Q-MN1-8).
- Penyedia pengiriman email dan alamat pengirim (Q-MN1-9).
- Masa berlaku token reset password; usulan 60 menit (Q-MN1-10).
- Masa berlaku token undangan aktivasi; usulan 7 hari (Q-MN1-12).
- Rate limit permintaan reset/undangan per email/IP (Q-MN1-13).
- Masa retensi audit log dan siapa saja yang boleh menghapusnya (Q-MN1-14).
- Migrasi data: akun lama yang terlanjur memiliki lebih dari satu keanggotaan
  perlu dipisah menjadi akun per sekolah, dan indeks email global perlu diganti
  menjadi unik per sekolah (email boleh sama, password wajib beda) (Q-MN1-15).
- Batas impor massal pegawai/wali: MN1 menyediakan pembuatan akun + undangan;
  impor datanya berada di MN3 (guru/pegawai) dan MN2 (siswa/wali) (Q-MN1-16).
- Verifikasi email dan MFA belum diputuskan masuk lingkup atau tidak (Q-MN1-17).
- Modul nonaktif ditolak dengan `403` atau `404` (Q-MN1-18).
- Pengelolaan katalog modul: hanya `GET /modules` dengan katalog di-seed, atau
  dapat dikelola lewat API (Q-MN1-19).
- Guard admin terakhir: baru diterapkan pada `DELETE /users`; apakah juga
  berlaku untuk `PATCH status=inactive` (Q-MN1-20).
- Sumber hak Super Admin platform: `users.is_super_admin` (bootstrap) atau
  penugasan peran (Q-MN1-21).
- Hak akses `staf` per modul belum dirinci (Q-MN1-11).

Catatan: dokumen teknis saat ini mendeskripsikan backend yang **sudah
berjalan** dengan model multi-membership dan email unik global. Keputusan
2026-12-13 di atas belum diimplementasikan dan harus dijadikan work item
tersendiri.

## Out of Scope

- Seluruh modul bisnis: Master Siswa, Master Guru, Jadwal, Absensi, CBT, SPP, Penerimaan Siswa Baru, eRaport, Assets.
- Penagihan paket platform.
- Kustomisasi peran per sekolah.
- Verifikasi email untuk aktivasi akun, dan MFA — belum disebut README dan belum diputuskan.
- Pembuatan akun untuk wali murid yang belum memiliki email (data tetap dimaster, akun menyusul).
- Pembukaan menu audit log untuk Admin Sekolah (fitur dan endpoint dibuat, UI disembunyikan).
- Kebijakan retensi data di luar audit log — belum diputuskan.

## Technical Docs

- [UI Flow](Technical/UI_Flow.md)
- [Data Model](Technical/Data_Model.md)
- [API Contract](Technical/API_Contract.md)

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN1-Platform-Foundation/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
