# Backend Work Items — Sprint 8: Assets

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-801 — Kategori Aset

**Objective:** Menyediakan pengelolaan kategori aset per sekolah.

**Scope:**
- Daftar, tambah, ubah, dan hapus kategori.
- Validasi nama unik per sekolah.
- Pencegahan hapus kategori yang dipakai.

**Sumber:** `API_Contract.md` endpoint 1; `UI_Flow.md` Alur 1.

**Dependencies:** Sprint 1.

**Deliverables:**
- Endpoint kategori.
- Validasi dan tes.

**Acceptance Criteria:**
- Kategori dapat dibuat dan diubah.
- Nama duplikat dalam sekolah yang sama ditolak `409`.
- Kategori yang dipakai aset tidak dapat dihapus.
- Kategori sekolah lain tidak dapat diakses.

**Exclusions:** Kategori global lintas sekolah.

**Blocking Questions:** Apakah kategori dapat dikustomisasi bebas.

## WI-BE-802 — CRUD Aset

**Objective:** Menyediakan pencatatan dan pengelolaan aset.

**Scope:**
- Daftar, tambah, detail, ubah, dan hentikan aset.
- Pencarian dan filter.
- Validasi kode aset unik.
- Validasi kategori.

**Sumber:** `API_Contract.md` endpoint 2–4; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-801.

**Deliverables:**
- Endpoint aset.
- Validasi.
- Tes CRUD dan isolasi sekolah.

**Acceptance Criteria:**
- Aset valid tersimpan dengan status `available`.
- Kode aset duplikat per sekolah ditolak `409`.
- Aset sekolah lain tidak dapat diakses.
- Aset yang masih ditugaskan tidak dapat dihentikan.
- Pencarian/filter berfungsi.

**Exclusions:** Nilai penyusutan, perawatan, pengadaan.

**Blocking Questions:** Field nilai/lokasi final.

## WI-BE-803 — Penugasan dan Pengembalian

**Objective:** Mencatat penugasan dan pengembalian aset.

**Scope:**
- Penugasan ke pengguna.
- Validasi status aset dan pengguna.
- Pengembalian dan pembaruan kondisi.
- Pencegahan penugasan ganda.

**Sumber:** `API_Contract.md` endpoint 5–6; `UI_Flow.md` Alur 3.

**Dependencies:** WI-BE-802.

**Deliverables:**
- Endpoint penugasan/pengembalian.
- Aturan satu penugasan aktif.
- Tes konflik dan isolasi.

**Acceptance Criteria:**
- Aset `available` dapat ditugaskan.
- Aset `assigned` tidak dapat ditugaskan lagi.
- Pengguna lintas sekolah ditolak.
- Pengembalian menutup penugasan dan mengubah status.
- Kondisi saat kembali tersimpan.

**Exclusions:** Penugasan ke lokasi, approval.

**Blocking Questions:** Model penugasan pengguna vs lokasi.

## WI-BE-804 — Kondisi dan Riwayat Aset

**Objective:** Mencatat perubahan kondisi dan riwayat aset.

**Scope:**
- Perubahan kondisi.
- Riwayat penugasan dan kondisi.
- Validasi enum kondisi.
- Retensi riwayat.

**Sumber:** `API_Contract.md` endpoint 7; `UI_Flow.md` Alur 4.

**Dependencies:** WI-BE-803.

**Deliverables:**
- Endpoint riwayat.
- Pencatatan perubahan.
- Tes riwayat.

**Acceptance Criteria:**
- Kondisi tidak valid ditolak `400`.
- Perubahan kondisi tercatat dengan waktu dan pelaku jika audit diaktifkan.
- Riwayat tidak dapat dihapus melalui API.
- Riwayat hanya dapat diakses sekolah terkait.

**Exclusions:** Perawatan dan servis.

**Blocking Questions:** Kebutuhan audit trail.

## WI-BE-805 — Otorisasi dan Pengujian Assets

**Objective:** Memastikan modul aset aman dan sesuai kontrak.

**Scope:**
- Otorisasi Admin Sekolah.
- Akses lihat untuk Guru jika disetujui.
- Isolasi aset per sekolah.
- Tes kontrak dan regresi.

**Sumber:** `API_Contract.md`; `UI_Flow.md` Alur 5.

**Dependencies:** WI-BE-801 s.d. WI-BE-804.

**Deliverables:**
- Guard otorisasi.
- Tes akses.
- Catatan deviasi.

**Acceptance Criteria:**
- Pengguna lintas sekolah ditolak.
- Guru tidak dapat mengubah aset.
- Seluruh endpoint memiliki tes sukses/gagal.
- Deviasi kontrak terdokumentasi.

**Exclusions:** Uji beban dan uji keamanan lanjutan.

**Blocking Questions:** Apakah Guru dapat melihat aset terkait.
