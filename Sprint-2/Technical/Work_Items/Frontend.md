# Frontend Work Items — Sprint 2: Master Data Siswa dan Guru

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).
>
> Frontend tidak boleh mengarang field atau struktur respons. Perbedaan kontrak harus dilaporkan.

## WI-FE-201 — Daftar dan Pencarian Siswa

**Objective:** Menampilkan daftar siswa dengan pencarian, filter, dan pagination.

**Scope:**
- Tabel/list siswa.
- Pencarian nama/NIS/NISN.
- Filter status dan gender.
- Pagination.
- State loading, empty, error.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1.

**Dependencies:** WI-BE-201; WI-FE-101.

**Deliverables:**
- Halaman daftar siswa.
- Integrasi query dan pagination.
- State kosong dan error jaringan.

**Acceptance Criteria:**
- Daftar menampilkan data dari API tanpa field karangan.
- Pencarian mengirim query yang sesuai kontrak.
- State kosong membedakan "belum ada data" dan "tidak ada hasil".
- Error jaringan dapat dicoba ulang.

**Exclusions:** Impor massal.

**Blocking Questions:** Field yang boleh dicari/diurutkan.

## WI-FE-202 — Form dan Detail Siswa

**Objective:** Menyediakan form tambah/ubah dan halaman detail siswa.

**Scope:**
- Form field sesuai kontrak.
- Validasi client untuk field wajib dan format.
- Penanganan `400`, `409`, `403`, `404`.
- Konfirmasi nonaktifkan.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 2–5.

**Dependencies:** WI-BE-201, WI-BE-203 (jika penautan akun disetujui).

**Deliverables:**
- Form siswa.
- Halaman detail.
- Dialog konfirmasi nonaktifkan.

**Acceptance Criteria:**
- Field wajib divalidasi sebelum submit.
- Error duplikat NIS/NISN tampil jelas.
- Form ubah memuat data yang benar.
- Nonaktifkan meminta konfirmasi dan memperbarui daftar.

**Exclusions:** Relasi kelas dan wali siswa.

**Blocking Questions:** Field final siswa belum ditentukan.

## WI-FE-203 — Daftar dan Form Guru

**Objective:** Menyediakan pengelolaan data guru.

**Scope:**
- Daftar, pencarian, filter, dan pagination guru.
- Form tambah/ubah.
- Detail dan nonaktifkan.
- Penanganan error.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 6–8.

**Dependencies:** WI-BE-202, WI-BE-203 (jika penautan akun disetujui).

**Deliverables:**
- Halaman daftar guru.
- Form dan detail guru.
- Konfirmasi nonaktifkan.

**Acceptance Criteria:**
- Data guru tampil sesuai kontrak.
- NIP duplikat menampilkan error server.
- Form ubah memuat data yang benar.
- Aksi nonaktifkan memperbarui status di daftar.

**Exclusions:** Mata pelajaran dan jadwal.

**Blocking Questions:** Field final guru belum ditentukan.

## WI-FE-204 — Integrasi API dan Penanganan State

**Objective:** Menyatukan integrasi API master data dengan state yang konsisten.

**Scope:**
- Klien API untuk siswa/guru.
- Identifier dikirim via query: `schoolId` untuk list/create, `id` untuk detail/ubah/nonaktifkan.
- Normalisasi error.
- Loading, empty, success, error.
- Refresh data setelah mutasi.

**Sumber:** `API_Contract.md`; `UI_Flow.md`.

**Dependencies:** WI-FE-201 s.d. WI-FE-203.

**Deliverables:**
- Lapisan integrasi API.
- Komponen state bersama.
- Catatan error yang diketahui.

**Acceptance Criteria:**
- Tidak ada request ganda saat submit.
- Mutasi berhasil memperbarui daftar.
- Error `403` dan `404` ditampilkan sesuai konteks.
- Tidak ada data sekolah lain yang tampil.

**Exclusions:** Cache offline.

**Blocking Questions:** Stack frontend belum ditentukan.

## WI-FE-205 — Pengujian dan Penjagaan Akses UI

**Objective:** Memastikan UI hanya menampilkan aksi sesuai peran dan alur utama teruji.

**Scope:**
- Sembunyikan aksi tambah/ubah/nonaktifkan untuk peran lihat saja.
- Tes form validasi, daftar, dan detail.
- Uji state error.

**Sumber:** `UI_Flow.md` Alur 4.

**Dependencies:** WI-FE-201 s.d. WI-FE-204.

**Deliverables:**
- Tes komponen/alur.
- Catatan manual test.

**Acceptance Criteria:**
- Guru tidak melihat tombol mutasi.
- Pengguna lintas sekolah mendapat halaman akses ditolak.
- Tes alur tambah/ubah/nonaktifkan lulus.

**Exclusions:** Pengujian end-to-end skala penuh.

**Blocking Questions:** Apakah Guru boleh melihat data siswa?
