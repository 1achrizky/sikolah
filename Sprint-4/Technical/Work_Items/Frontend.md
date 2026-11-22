# Frontend Work Items — Sprint 4: Penerimaan Siswa Baru

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-FE-401 — Halaman Pendaftaran Publik

**Objective:** Menyediakan halaman pendaftaran yang dapat diakses pendaftar tanpa akun.

**Scope:**
- Halaman informasi sekolah dan pendaftaran.
- Form calon siswa dan wali.
- Validasi client.
- State loading, sukses, error, dan pendaftaran ditutup.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1–2.

**Dependencies:** WI-BE-401.

**Deliverables:**
- Halaman publik per slug sekolah.
- Form pendaftaran.
- Tampilan nomor pendaftaran setelah sukses.

**Acceptance Criteria:**
- Sekolah tidak aktif menampilkan pesan yang sesuai.
- Field wajib divalidasi sebelum submit.
- Sukses menampilkan nomor pendaftaran.
- Error server ditampilkan tanpa menghapus input.
- Halaman tidak memerlukan login.

**Exclusions:** Unggah dokumen, pembayaran, cek status.

**Blocking Questions:** Field final dan persyaratan pendaftaran.

## WI-FE-402 — Daftar dan Detail Pendaftar

**Objective:** Memungkinkan Admin Sekolah meninjau pendaftar.

**Scope:**
- Daftar pendaftar dengan filter status dan pencarian.
- Detail pendaftar.
- State kosong dan error.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 3–4.

**Dependencies:** WI-BE-402; WI-FE-101.

**Deliverables:**
- Halaman daftar pendaftar.
- Halaman detail.
- Integrasi API.

**Acceptance Criteria:**
- Daftar hanya menampilkan pendaftar sekolah aktif.
- Filter status berfungsi.
- Detail menampilkan status dan catatan keputusan.
- State kosong dibedakan dari error.

**Exclusions:** Ekspor data, aksi massal.

**Blocking Questions:** Apakah data pendaftar dapat diubah admin.

## WI-FE-403 — Keputusan Penerimaan

**Objective:** Menyediakan UI untuk memberi keputusan penerimaan.

**Scope:**
- Pilihan accepted/rejected/waitlisted.
- Catatan keputusan.
- Konfirmasi.
- Penanganan status tidak valid.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 6.

**Dependencies:** WI-BE-403.

**Deliverables:**
- Form keputusan.
- Dialog konfirmasi.
- Penanganan error `409`.

**Acceptance Criteria:**
- Hanya status yang diizinkan yang dapat dipilih.
- Catatan tersimpan.
- Keputusan pada data `converted` tidak tersedia.
- Status terbaru tampil setelah simpan.

**Exclusions:** Pengumuman publik, notifikasi.

**Blocking Questions:** Apakah keputusan dapat diubah.

## WI-FE-404 — Konversi Pendaftar

**Objective:** Menyediakan alur konversi pendaftar accepted menjadi siswa.

**Scope:**
- Tombol konversi untuk status `accepted`.
- Ringkasan data yang akan dibuat.
- Konfirmasi.
- Penanganan `409` dan status tidak memenuhi.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 7.

**Dependencies:** WI-BE-404.

**Deliverables:**
- Alur konversi.
- Tautan ke data siswa setelah sukses.
- State error.

**Acceptance Criteria:**
- Tombol konversi hanya muncul untuk `accepted`.
- Konfirmasi menampilkan data yang akan dibuat.
- Konversi ganda ditolak dengan pesan jelas.
- Sukses menampilkan tautan ke siswa.

**Exclusions:** Pengisian NIS/NISN otomatis.

**Blocking Questions:** Field tambahan saat konversi.

## WI-FE-405 — State, Akses, dan Pengujian

**Objective:** Memastikan alur PSB konsisten dan aman di UI.

**Scope:**
- Guard halaman admin.
- State loading/empty/error.
- Tes form publik, daftar, keputusan, dan konversi.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-401 s.d. WI-FE-404.

**Deliverables:**
- Guard akses.
- Tes alur.
- Catatan manual test.

**Acceptance Criteria:**
- Halaman admin tidak dapat diakses tanpa peran yang sesuai.
- Form publik tidak membutuhkan sesi.
- Tes alur pendaftaran dan keputusan lulus.

**Exclusions:** Uji end-to-end skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
