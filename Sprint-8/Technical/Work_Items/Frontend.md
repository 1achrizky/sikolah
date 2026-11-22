# Frontend Work Items — Sprint 8: Assets

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-FE-801 — UI Kategori Aset

**Objective:** Memungkinkan Admin mengelola kategori aset.

**Scope:**
- Daftar kategori.
- Form tambah/ubah.
- Konfirmasi hapus.
- State loading, empty, error.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1.

**Dependencies:** WI-BE-801; WI-FE-101.

**Deliverables:**
- Halaman kategori.
- Form dan dialog konfirmasi.
- Integrasi API.

**Acceptance Criteria:**
- Kategori dapat dibuat/diubah.
- Duplikat nama menampilkan error server.
- Kategori yang dipakai tidak dapat dihapus.
- State kosong jelas.

**Exclusions:** Impor kategori.

**Blocking Questions:** Aturan kustomisasi kategori.

## WI-FE-802 — Daftar dan Form Aset

**Objective:** Memungkinkan Admin mengelola data aset.

**Scope:**
- Daftar aset dengan pencarian/filter.
- Form tambah/ubah.
- Detail aset.
- Aksi hentikan aset.
- State loading, empty, error.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 2–4.

**Dependencies:** WI-BE-802.

**Deliverables:**
- Halaman aset.
- Form dan detail.
- Integrasi API.

**Acceptance Criteria:**
- Aset tampil sesuai kontrak.
- Kode aset duplikat menampilkan error.
- Filter status/kondisi berfungsi.
- Aset yang masih ditugaskan tidak menampilkan aksi hentikan.

**Exclusions:** QR/barcode, ekspor laporan.

**Blocking Questions:** Field nilai/lokasi final.

## WI-FE-803 — UI Penugasan dan Pengembalian

**Objective:** Menyediakan alur penugasan dan pengembalian aset.

**Scope:**
- Aksi tugaskan untuk aset `available`.
- Pilih pengguna.
- Aksi kembalikan dengan kondisi.
- Konfirmasi dan state error.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 5–6.

**Dependencies:** WI-BE-803.

**Deliverables:**
- Form penugasan.
- Form pengembalian.
- Integrasi API.

**Acceptance Criteria:**
- Aksi sesuai status aset.
- Pengguna lintas sekolah tidak dapat dipilih.
- Penugasan ganda ditolak dengan pesan jelas.
- Pengembalian memperbarui status dan kondisi.

**Exclusions:** Penugasan ke lokasi, approval.

**Blocking Questions:** Model penugasan final.

## WI-FE-804 — UI Kondisi dan Riwayat

**Objective:** Menampilkan dan memperbarui kondisi aset serta riwayatnya.

**Scope:**
- Ubah kondisi.
- Tampilan riwayat penugasan/kondisi.
- State kosong/error.

**Sumber:** `UI_Flow.md` Alur 4; `API_Contract.md` endpoint 7.

**Dependencies:** WI-BE-804.

**Deliverables:**
- Form kondisi.
- Halaman riwayat.
- Integrasi API.

**Acceptance Criteria:**
- Kondisi valid dapat disimpan.
- Riwayat tampil kronologis.
- Riwayat tidak memiliki aksi hapus.
- Error server ditampilkan.

**Exclusions:** Perawatan/servis.

**Blocking Questions:** Kebutuhan audit.

## WI-FE-805 — State, Akses, dan Pengujian

**Objective:** Memastikan alur aset konsisten dan aman.

**Scope:**
- Guard halaman berdasarkan peran.
- State loading/empty/error.
- Tes alur kategori, aset, penugasan, dan pengembalian.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-801 s.d. WI-FE-804.

**Deliverables:**
- Guard akses.
- Tes alur.
- Catatan manual test.

**Acceptance Criteria:**
- Guru tidak melihat aksi mutasi.
- Pengguna lintas sekolah mendapat akses ditolak.
- Tes penugasan dan pengembalian lulus.

**Exclusions:** Uji end-to-end skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
