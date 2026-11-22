# Frontend Work Items — Sprint 5: SPP

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-FE-501 — Daftar dan Form Tagihan

**Objective:** Memungkinkan Admin Sekolah mengelola tagihan.

**Scope:**
- Daftar tagihan dengan filter siswa/status/periode.
- Form tambah/ubah tagihan.
- Aksi batalkan dengan konfirmasi.
- State loading, empty, error.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1–3.

**Dependencies:** WI-BE-501; WI-FE-101.

**Deliverables:**
- Halaman daftar tagihan.
- Form tagihan.
- Integrasi API.

**Acceptance Criteria:**
- Daftar hanya menampilkan tagihan sekolah aktif.
- Nominal nol/negatif ditolak di client.
- Status tagihan tampil konsisten.
- Pembatalan memperbarui daftar.

**Exclusions:** Pembuatan tagihan massal otomatis.

**Blocking Questions:** Skema tagihan dan aturan duplikasi.

## WI-FE-502 — Pencatatan Pembayaran

**Objective:** Menyediakan UI pencatatan pembayaran pada tagihan.

**Scope:**
- Form nominal, tanggal, metode, referensi.
- Validasi terhadap sisa tagihan.
- Konfirmasi dan state sukses/gagal.
- Tampilan status setelah pembayaran.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 4–5.

**Dependencies:** WI-BE-502.

**Deliverables:**
- Form pembayaran.
- Riwayat pembayaran.
- Penanganan error.

**Acceptance Criteria:**
- Nominal melebihi sisa ditolak sebelum submit.
- Pembayaran berhasil memperbarui status tagihan.
- Input tidak hilang saat server gagal.
- Riwayat menampilkan data sesuai kontrak.

**Exclusions:** Payment gateway, kuitansi, pembatalan pembayaran.

**Blocking Questions:** Kelebihan bayar dan pembayaran sebagian.

## WI-FE-503 — Portal Tagihan Siswa/Wali

**Objective:** Memungkinkan Siswa/Wali melihat tagihan dan riwayat pembayaran.

**Scope:**
- Daftar tagihan siswa terkait.
- Detail tagihan dan pembayaran.
- State kosong/error.
- Penjagaan akses.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 6 dan 5.

**Dependencies:** WI-BE-503.

**Deliverables:**
- Halaman tagihan siswa.
- Detail dan riwayat.
- Guard akses.

**Acceptance Criteria:**
- Siswa/Wali hanya melihat data terkait.
- Tagihan batal tidak ditampilkan sebagai kewajiban aktif.
- State kosong jelas.
- Tidak ada aksi admin yang terlihat.

**Exclusions:** Pembayaran online.

**Blocking Questions:** Relasi wali ke siswa.

## WI-FE-504 — Laporan Tunggakan

**Objective:** Menampilkan daftar tunggakan untuk Admin Sekolah.

**Scope:**
- Filter periode.
- Ringkasan total tunggakan.
- Detail per siswa.
- State kosong/error.

**Sumber:** `UI_Flow.md` Alur 4; `API_Contract.md` endpoint 7.

**Dependencies:** WI-BE-503.

**Deliverables:**
- Halaman tunggakan.
- Integrasi filter.
- Tautan ke tagihan siswa.

**Acceptance Criteria:**
- Total sesuai detail.
- Filter periode berfungsi.
- Tagihan lunas/batal tidak muncul.
- State kosong jelas.

**Exclusions:** Ekspor laporan, filter kelas jika master belum ada.

**Blocking Questions:** Filter kelas.

## WI-FE-505 — State, Akses, dan Pengujian

**Objective:** Memastikan alur SPP konsisten dan aman di UI.

**Scope:**
- Guard halaman admin vs siswa/wali.
- State loading/empty/error.
- Tes alur tagihan dan pembayaran.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-501 s.d. WI-FE-504.

**Deliverables:**
- Guard akses.
- Tes alur.
- Catatan manual test.

**Acceptance Criteria:**
- Siswa/Wali tidak dapat membuka halaman admin SPP.
- Aksi admin tidak tampil untuk peran lain.
- Tes pencatatan pembayaran dan perubahan status lulus.

**Exclusions:** Uji end-to-end skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
