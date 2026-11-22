# Backend Work Items — Sprint 2: Master Data Siswa dan Guru

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-201 — CRUD Data Siswa

**Objective:** Menyediakan pengelolaan data induk siswa per sekolah.

**Scope:**
- Daftar, tambah, detail, ubah, dan nonaktifkan siswa.
- Identifier via query: `schoolId` untuk list/create, `id` untuk detail/ubah/nonaktifkan.
- Pencarian dan filter status/gender.
- Validasi field dan duplikasi NIS/NISN.

**Sumber:** `API_Contract.md` endpoint 1–5; `UI_Flow.md` Alur 1–2.

**Dependencies:** Sprint 1 selesai (auth, tenant, peran).

**Deliverables:**
- Endpoint siswa.
- Validasi dan error konsisten.
- Tes CRUD dan isolasi sekolah.

**Acceptance Criteria:**
- Admin Sekolah dapat membuat siswa dan data tersimpan.
- NIS/NISN duplikat dalam sekolah yang sama ditolak `409`.
- Siswa sekolah lain tidak dapat dibaca/diubah.
- Nonaktifkan mengubah status, bukan menghapus data.
- Pencarian mengembalikan hasil yang sesuai.

**Exclusions:** Kelas/rombel, impor massal, relasi wali.

**Blocking Questions:** Field final dan kewajiban NIS/NISN.

## WI-BE-202 — CRUD Data Guru

**Objective:** Menyediakan pengelolaan data induk guru per sekolah.

**Scope:**
- Daftar, tambah, detail, ubah, dan nonaktifkan guru.
- Identifier via query: `schoolId` untuk list/create, `id` untuk detail/ubah/nonaktifkan.
- Pencarian dan filter status/gender.
- Validasi field dan duplikasi NIP.

**Sumber:** `API_Contract.md` endpoint 6–8; `UI_Flow.md` Alur 3.

**Dependencies:** Sprint 1; dapat berjalan paralel dengan WI-BE-201.

**Deliverables:**
- Endpoint guru.
- Validasi dan error konsisten.
- Tes CRUD dan isolasi sekolah.

**Acceptance Criteria:**
- Admin Sekolah dapat membuat guru dan data tersimpan.
- NIP duplikat dalam sekolah yang sama ditolak `409`.
- Guru sekolah lain tidak dapat dibaca/diubah.
- Nonaktifkan mengubah status, bukan menghapus data.

**Exclusions:** Mata pelajaran, jadwal, impor massal.

**Blocking Questions:** Field final dan kewajiban NIP.

## WI-BE-203 — Penautan Akun Siswa dan Guru

**Objective:** Menautkan data siswa/guru ke akun pengguna sekolah jika aturan ini disetujui.

**Scope:**
- Validasi `userId` berasal dari sekolah yang sama.
- Validasi peran pengguna sesuai tipe data.
- Pencegahan satu akun ditautkan ke banyak data jika aturan melarang.

**Sumber:** `API_Contract.md` endpoint 2, 4, 7, 8.

**Dependencies:** WI-BE-201, WI-BE-202, WI-BE-103.

**Deliverables:**
- Validasi penautan.
- Tes kasus akun lintas sekolah dan peran salah.

**Acceptance Criteria:**
- `userId` sekolah lain ditolak `400` atau `403`.
- Akun dengan peran tidak sesuai ditolak.
- Aturan satu-ke-satu atau satu-ke-banyak sesuai keputusan produk.

**Exclusions:** Pembuatan akun otomatis dan undangan.

**Blocking Questions:** Apakah penautan akun diperlukan? **Blocked sampai keputusan produk.**

## WI-BE-204 — Pencarian, Pagination, dan Penanganan Duplikat

**Objective:** Menyediakan pencarian dan pagination yang konsisten untuk data siswa/guru.

**Scope:**
- Query `schoolId`, `search`, `status`, `gender`, `page`, `per_page`.
- Query `id` untuk operasi single-resource.
- Whitelist query dan penolakan query tak dikenal.
- Batas maksimum `per_page`.
- Penanganan indeks unik NIS/NISN/NIP.

**Sumber:** `API_Contract.md` endpoint 1 dan 6.

**Dependencies:** WI-BE-201, WI-BE-202.

**Deliverables:**
- Query teruji.
- Metadata pagination konsisten.
- Penanganan race condition duplikasi.

**Acceptance Criteria:**
- `per_page` di luar batas ditolak atau dinormalisasi sesuai kontrak.
- Pencarian tidak membocorkan data sekolah lain.
- Duplikasi bersamaan tetap menghasilkan `409`.

**Exclusions:** Pencarian fuzzy lanjutan.

**Blocking Questions:** Field yang boleh dicari/diurutkan.

## WI-BE-205 — Otorisasi dan Pengujian Master Data

**Objective:** Memastikan hanya peran berwenang yang dapat mengelola/master data.

**Scope:**
- Admin Sekolah: tambah/ubah/nonaktifkan.
- Guru: lihat saja (jika disetujui).
- Pengguna lintas sekolah: ditolak.
- Tes otorisasi dan regresi.

**Sumber:** `API_Contract.md`; `UI_Flow.md` Alur 4.

**Dependencies:** WI-BE-201 s.d. WI-BE-204.

**Deliverables:**
- Matriks otorisasi teruji.
- Tes regresi endpoint master data.

**Acceptance Criteria:**
- Guru tidak dapat menambah/mengubah data.
- Pengguna tanpa peran ditolak `403`.
- Seluruh endpoint master data memiliki tes sukses dan gagal.

**Exclusions:** Audit trail.

**Blocking Questions:** Apakah Guru boleh melihat data siswa?
