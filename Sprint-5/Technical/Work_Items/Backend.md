# Backend Work Items — Sprint 5: SPP

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-501 — CRUD Tagihan dan Status

**Objective:** Menyediakan pengelolaan tagihan siswa dengan status yang konsisten.

**Scope:**
- Daftar, tambah, detail, ubah, dan batalkan tagihan.
- Validasi siswa dan nominal.
- Perhitungan status tagihan.

**Sumber:** `API_Contract.md` endpoint 1–3; `UI_Flow.md` Alur 1.

**Dependencies:** Sprint 2 (data siswa); Sprint 1 (tenant).

**Deliverables:**
- Endpoint tagihan.
- Aturan status.
- Tes validasi dan isolasi sekolah.

**Acceptance Criteria:**
- Tagihan valid tersimpan dengan status `unpaid`.
- Nominal nol/negatif ditolak `400`.
- Siswa lintas sekolah ditolak.
- Pembatalan mengubah status menjadi `cancelled`.
- Status tidak berubah menjadi `paid` tanpa pembayaran.

**Exclusions:** Pembuatan tagihan otomatis, diskon, denda.

**Blocking Questions:** Skema tagihan dan aturan duplikasi.

## WI-BE-502 — Pencatatan Pembayaran

**Objective:** Mencatat pembayaran dan memperbarui status tagihan secara akurat.

**Scope:**
- Simpan pembayaran.
- Validasi nominal terhadap sisa tagihan.
- Perhitungan `paidAmount` dan status.
- Pencegahan pembayaran pada tagihan batal/lunas.

**Sumber:** `API_Contract.md` endpoint 4–5; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-501.

**Deliverables:**
- Endpoint pembayaran.
- Perhitungan status.
- Tes pembayaran sebagian, lunas, dan melebihi sisa.

**Acceptance Criteria:**
- Pembayaran valid menambah `paidAmount`.
- Status berubah menjadi `partial` atau `paid` sesuai total.
- Nominal melebihi sisa ditolak `400` (jika aturan ini disetujui).
- Tagihan `cancelled` tidak dapat menerima pembayaran.
- Pembayaran tidak dapat merujuk tagihan sekolah lain.

**Exclusions:** Payment gateway, pembatalan pembayaran, kuitansi.

**Blocking Questions:** Kelebihan bayar dan idempotensi.

## WI-BE-503 — Tagihan Siswa dan Laporan Tunggakan

**Objective:** Menyediakan tampilan tagihan per siswa dan laporan tunggakan.

**Scope:**
- Daftar tagihan siswa.
- Ringkasan total dan sisa.
- Laporan tunggakan per periode.
- Akses Siswa/Wali terkait.

**Sumber:** `API_Contract.md` endpoint 6–7; `UI_Flow.md` Alur 3–4.

**Dependencies:** WI-BE-501, WI-BE-502.

**Deliverables:**
- Endpoint tagihan siswa.
- Endpoint tunggakan.
- Tes konsistensi total.

**Acceptance Criteria:**
- Total tunggakan sama dengan jumlah sisa tagihan yang memenuhi filter.
- Siswa/Wali hanya melihat data terkait.
- Tagihan batal tidak masuk tunggakan.
- Filter periode berfungsi.

**Exclusions:** Ekspor PDF/Excel, laporan lintas sekolah.

**Blocking Questions:** Relasi wali ke siswa dan filter kelas.

## WI-BE-504 — Integritas Keuangan dan Otorisasi

**Objective:** Memastikan transaksi keuangan tidak dapat dimanipulasi lintas sekolah atau oleh peran tidak berwenang.

**Scope:**
- Otorisasi Admin Sekolah.
- Isolasi tagihan/pembayaran per sekolah.
- Validasi kepemilikan siswa.
- Pencegahan perubahan nominal setelah pembayaran.

**Sumber:** `API_Contract.md`; `UI_Flow.md` Alur 2–3.

**Dependencies:** WI-BE-501 s.d. WI-BE-503.

**Deliverables:**
- Guard otorisasi.
- Tes integritas nominal dan tenant.
- Catatan aturan audit.

**Acceptance Criteria:**
- Pengguna lintas sekolah ditolak.
- Nominal tagihan tidak dapat diturunkan di bawah total pembayaran.
- Siswa/Wali tidak dapat mencatat pembayaran.
- Tidak ada endpoint keuangan tanpa pemeriksaan tenant.

**Exclusions:** Audit trail penuh jika belum disetujui.

**Blocking Questions:** Siapa yang boleh membatalkan pembayaran.

## WI-BE-505 — Pengujian Kontrak dan Data Uji

**Objective:** Memastikan endpoint SPP sesuai kontrak dan siap diintegrasikan.

**Scope:**
- Tes kontrak seluruh endpoint.
- Seed siswa, tagihan, dan pembayaran.
- Dokumentasi deviasi.

**Sumber:** `API_Contract.md`.

**Dependencies:** WI-BE-501 s.d. WI-BE-504.

**Deliverables:**
- Suite tes kontrak.
- Data seed.
- Catatan deviasi.

**Acceptance Criteria:**
- Seluruh endpoint memiliki tes sukses/gagal.
- Format respons konsisten.
- Perhitungan status teruji.

**Exclusions:** Uji beban dan uji keamanan lanjutan.

**Blocking Questions:** Stack pengujian belum ditentukan.
