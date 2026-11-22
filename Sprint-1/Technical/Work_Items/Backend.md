# Backend Work Items — Sprint 1: Fondasi Platform Multi-School

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).
>
> Work item yang bergantung pada keputusan terbuka ditandai **Blocked** atau **Berisiko**.

## WI-BE-101 — Autentikasi dan Sesi

**Objective:** Menyediakan login, logout, dan pengambilan identitas pengguna aktif.

**Scope:**
- Validasi kredensial.
- Penerbitan dan pembatalan sesi/token.
- Pengembalian data pengguna, peran, dan keanggotaan sekolah.
- Penolakan akun tidak aktif.

**Sumber:** `API_Contract.md` endpoint 1–3; `UI_Flow.md` Alur 1.

**Dependencies:** Tidak ada.

**Deliverables:**
- Endpoint login, logout, dan current user.
- Validasi input dan error yang konsisten.
- Pengujian otomatis untuk kredensial valid, salah, dan akun nonaktif.

**Acceptance Criteria:**
- Kredensial valid menghasilkan `200` dan data pengguna tanpa password/hash.
- Kredensial salah menghasilkan `401`.
- Akun nonaktif menghasilkan `403`.
- Logout membuat sesi/token tidak dapat digunakan kembali.
- `GET /auth/me` mengembalikan pengguna yang sama dengan sesi aktif.

**Exclusions:** Reset password, verifikasi email, MFA.

**Blocking Questions:** Mekanisme autentikasi final belum ditentukan.

## WI-BE-102 — Manajemen Sekolah dan Modul

**Objective:** Memungkinkan Super Admin membuat sekolah dan mengatur modul aktif.

**Scope:**
- CRUD sekolah sesuai kontrak.
- Katalog modul.
- Pengaktifan/penonaktifan modul per sekolah.
- Validasi kode modul dan slug unik.

**Sumber:** `API_Contract.md` endpoint 4–8; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-101 untuk autentikasi dan otorisasi.

**Deliverables:**
- Endpoint katalog modul, sekolah, dan modul sekolah.
- Seed katalog modul sesuai daftar README.
- Pengujian validasi dan otorisasi.

**Acceptance Criteria:**
- Super Admin dapat membuat sekolah dan slug duplikat ditolak `409`.
- Modul yang tidak dikenal ditolak `400`.
- Perubahan modul tersimpan dan terbaca kembali.
- Pengguna non-Super Admin tidak dapat mengubah katalog/modul sekolah.

**Exclusions:** Penagihan paket platform, profil sekolah lanjutan yang belum ditentukan.

**Blocking Questions:** Apakah katalog modul dapat diubah dari UI?

## WI-BE-103 — Pengguna dan Peran Sekolah

**Objective:** Memungkinkan Admin Sekolah mengelola pengguna dan peran di sekolahnya.

**Scope:**
- Daftar, tambah, ubah, dan nonaktifkan pengguna.
- Validasi peran yang diizinkan.
- Pencegahan eskalasi ke `super_admin` oleh Admin Sekolah.
- Pembatasan pengguna hanya pada sekolah yang sesuai.

**Sumber:** `API_Contract.md` endpoint 9; `UI_Flow.md` Alur 3.

**Dependencies:** WI-BE-101, WI-BE-102.

**Deliverables:**
- Endpoint pengguna sekolah.
- Aturan otorisasi per peran.
- Pengujian eskalasi peran dan akses lintas sekolah.

**Acceptance Criteria:**
- Admin Sekolah dapat menambah Guru/Siswa/Wali Siswa.
- Admin Sekolah gagal `403` saat mencoba menetapkan `super_admin`.
- Email duplikat ditolak `409`.
- Pengguna dari sekolah lain tidak dapat diubah.
- Admin terakhir tidak dapat dinonaktifkan (jika aturan ini disetujui).

**Exclusions:** Undangan email, reset password, profil pengguna lanjutan.

**Blocking Questions:** Email unik global atau per sekolah; hard delete atau nonaktifkan.

## WI-BE-104 — Isolasi Tenant dan Otorisasi Modul

**Objective:** Memastikan seluruh endpoint sekolah menegakkan kepemilikan sekolah dan modul aktif.

**Scope:**
- Middleware/guard untuk memeriksa membership sekolah.
- Pemeriksaan peran pada endpoint sensitif.
- Pemeriksaan modul aktif untuk endpoint modul.
- Penolakan akses lintas sekolah.

**Sumber:** `API_Contract.md` Konvensi Umum; `UI_Flow.md` Alur 4.

**Dependencies:** WI-BE-101, WI-BE-102, WI-BE-103.

**Deliverables:**
- Guard otorisasi yang dapat digunakan ulang.
- Pengujian akses lintas sekolah dan modul nonaktif.
- Dokumentasi perilaku error `403`/`404`.

**Acceptance Criteria:**
- Pengguna sekolah A tidak dapat membaca/mengubah data sekolah B.
- Modul nonaktif tidak dapat diakses meskipun URL diketahui.
- Peran tanpa izin mendapat `403`.
- Tidak ada endpoint sekolah yang lolos tanpa pemeriksaan tenant.

**Exclusions:** Audit trail, kebijakan retensi.

**Blocking Questions:** Perilaku Super Admin terhadap data operasional sekolah.

## WI-BE-105 — Kontrak API dan Pengujian Integrasi

**Objective:** Memastikan implementasi sesuai kontrak proposal dan stabil untuk dikonsumsi frontend.

**Scope:**
- Tes kontrak untuk endpoint Sprint 1.
- Seed data sekolah, pengguna, dan modul.
- Dokumentasi contoh request/response aktual.

**Sumber:** `API_Contract.md`.

**Dependencies:** WI-BE-101 s.d. WI-BE-104.

**Deliverables:**
- Suite tes kontrak.
- Data seed untuk pengujian frontend.
- Catatan perbedaan antara kontrak dan implementasi.

**Acceptance Criteria:**
- Seluruh endpoint Sprint 1 memiliki tes sukses dan gagal.
- Format error dan list konsisten.
- Perbedaan kontrak terdokumentasi, tidak disembunyikan.

**Exclusions:** Pengujian performa dan keamanan lanjutan.

**Blocking Questions:** Stack pengujian belum ditentukan.
