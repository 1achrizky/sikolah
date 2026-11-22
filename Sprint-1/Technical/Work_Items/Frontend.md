# Frontend Work Items — Sprint 1: Fondasi Platform Multi-School

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).
>
> Frontend tidak boleh mengarang struktur respons API. Perbedaan kontrak harus dilaporkan, bukan diakali di UI.

## WI-FE-101 — Halaman Login dan Sesi

**Objective:** Menyediakan halaman login dan pengelolaan sesi pengguna.

**Scope:**
- Form email dan password.
- Validasi field.
- State loading, error, dan sukses.
- Penyimpanan sesi sesuai mekanisme yang disetujui.
- Pengalihan ke dashboard atau pemilihan sekolah.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1–3.

**Dependencies:** WI-BE-101.

**Deliverables:**
- Halaman login responsif.
- Penanganan `401` dan `403`.
- Logout dan pembersihan sesi.

**Acceptance Criteria:**
- Field kosong menampilkan error tanpa mengirim request.
- Kredensial salah menampilkan pesan yang tidak membocorkan detail.
- Login berhasil mengarahkan ke dashboard yang sesuai.
- Pengguna dengan banyak sekolah melihat pilihan sekolah.
- Logout menghapus sesi dan mengarahkan ke login.

**Exclusions:** Reset password, MFA, registrasi mandiri.

**Blocking Questions:** Mekanisme penyimpanan sesi belum ditentukan.

## WI-FE-102 — Dashboard dan Manajemen Sekolah Super Admin

**Objective:** Memungkinkan Super Admin melihat, membuat, dan mengubah sekolah serta modul aktif.

**Scope:**
- Daftar sekolah dengan pencarian dan status.
- Form tambah/ubah sekolah.
- Pengaturan modul per sekolah.
- State loading, empty, error, dan sukses.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 4–8.

**Dependencies:** WI-BE-102; WI-FE-101 untuk sesi.

**Deliverables:**
- Halaman daftar dan form sekolah.
- Halaman pengaturan modul.
- Integrasi API dan penanganan error `409`.

**Acceptance Criteria:**
- Daftar sekolah menampilkan state kosong yang jelas.
- Slug duplikat menampilkan error dari server.
- Perubahan modul tercermin setelah disimpan.
- Hanya Super Admin yang dapat membuka halaman ini.

**Exclusions:** Penagihan platform, profil sekolah lanjutan.

**Blocking Questions:** Field profil sekolah yang final belum ditentukan.

## WI-FE-103 — Manajemen Pengguna Sekolah

**Objective:** Memungkinkan Admin Sekolah mengelola pengguna dan peran.

**Scope:**
- Daftar pengguna dengan filter peran/status.
- Form tambah dan ubah pengguna.
- Aksi nonaktifkan dengan konfirmasi.
- Penanganan error validasi dan konflik email.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 9.

**Dependencies:** WI-BE-103; WI-FE-101.

**Deliverables:**
- Halaman daftar dan form pengguna.
- Integrasi API.
- Penjagaan UI agar opsi `super_admin` tidak tersedia bagi Admin Sekolah.

**Acceptance Criteria:**
- Admin Sekolah tidak melihat opsi peran Super Admin.
- Email duplikat menampilkan pesan dari server.
- Pengguna nonaktif tidak dapat login (diverifikasi lewat backend).
- Aksi berhasil memperbarui daftar tanpa reload penuh.

**Exclusions:** Undangan email, reset password, profil pengguna lanjutan.

**Blocking Questions:** Aturan hard delete vs nonaktifkan.

## WI-FE-104 — Navigasi Berbasis Peran dan Guard Modul

**Objective:** Menampilkan menu sesuai peran dan modul aktif, serta mencegah akses halaman tanpa izin.

**Scope:**
- Menu dinamis berdasarkan peran dan modul aktif.
- Guard rute.
- Halaman akses ditolak dan modul tidak tersedia.
- Indikator sekolah aktif.

**Sumber:** `UI_Flow.md` Alur 4; `API_Contract.md` Konvensi Umum.

**Dependencies:** WI-FE-101; WI-BE-104.

**Deliverables:**
- Konfigurasi menu per peran.
- Guard rute dan halaman fallback.
- Indikator sekolah aktif.

**Acceptance Criteria:**
- Menu yang tidak diizinkan tidak tampil.
- Akses langsung ke URL terlarang menampilkan halaman akses ditolak.
- Modul nonaktif tidak muncul di menu.
- Pengguna dapat melihat sekolah aktif yang sedang dipakai.

**Exclusions:** Kustomisasi peran lanjutan.

**Blocking Questions:** Apakah Super Admin melihat menu operasional sekolah.

## WI-FE-105 — State Handling dan Pengujian UI

**Objective:** Memastikan pengalaman pengguna konsisten pada kondisi loading, kosong, sukses, dan gagal.

**Scope:**
- Komponen state bersama.
- Penanganan error jaringan.
- Pengujian komponen dan alur utama.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-101 s.d. WI-FE-104.

**Deliverables:**
- Komponen loading/empty/error.
- Tes untuk login, daftar sekolah, dan daftar pengguna.
- Catatan manual test.

**Acceptance Criteria:**
- Tidak ada halaman yang gagal tanpa pesan.
- Error jaringan dapat dicoba ulang.
- Tes alur login dan guard lulus.

**Exclusions:** Pengujian end-to-end lintas browser skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
