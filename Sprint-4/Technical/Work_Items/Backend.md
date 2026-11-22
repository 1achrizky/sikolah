# Backend Work Items — Sprint 4: Penerimaan Siswa Baru

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-401 — Pendaftaran Publik

**Objective:** Menyediakan endpoint publik untuk informasi dan pengajuan pendaftaran siswa baru.

**Scope:**
- Informasi pendaftaran berdasarkan slug sekolah.
- Validasi sekolah aktif.
- Penyimpanan pendaftaran.
- Pembuatan nomor pendaftaran.
- Rate limit/anti-spam dasar.

**Sumber:** `API_Contract.md` endpoint 1–2; `UI_Flow.md` Alur 1.

**Dependencies:** Sprint 1 (sekolah, slug); Sprint 2 (skema siswa).

**Deliverables:**
- Endpoint publik.
- Validasi input.
- Tes sekolah tidak aktif, validasi, dan rate limit.

**Acceptance Criteria:**
- Sekolah tidak aktif/tidak ditemukan menghasilkan `404`.
- Pendaftaran valid menghasilkan nomor pendaftaran unik.
- Data tersimpan pada sekolah yang benar.
- Request berlebihan ditolak `429` jika rate limit diaktifkan.
- Input tidak valid menghasilkan `400`.

**Exclusions:** Pembayaran, unggah dokumen, verifikasi email.

**Blocking Questions:** Periode, dokumen, biaya, dan aturan duplikat.

## WI-BE-402 — Daftar dan Detail Pendaftar

**Objective:** Menyediakan daftar dan detail pendaftar untuk Admin Sekolah.

**Scope:**
- Daftar dengan pencarian/filter status.
- Detail pendaftar.
- Pembatasan data per sekolah.

**Sumber:** `API_Contract.md` endpoint 3–5; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-401.

**Deliverables:**
- Endpoint daftar/detail.
- Tes isolasi sekolah.

**Acceptance Criteria:**
- Admin hanya melihat pendaftar sekolahnya.
- Filter status berfungsi.
- Detail pendaftar lain menghasilkan `403`/`404`.
- Data konversi (`studentId`) tampil jika ada.

**Exclusions:** Ekspor data.

**Blocking Questions:** Apakah Admin boleh mengubah data pendaftar.

## WI-BE-403 — Keputusan Pendaftaran

**Objective:** Mencatat keputusan penerimaan dengan status yang valid.

**Scope:**
- Transisi status.
- Catatan keputusan.
- Validasi transisi.
- Pencegahan keputusan pada data yang sudah dikonversi.

**Sumber:** `API_Contract.md` endpoint 6; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-402.

**Deliverables:**
- Endpoint keputusan.
- Aturan transisi status.
- Tes transisi valid/tidak valid.

**Acceptance Criteria:**
- Keputusan valid mengubah status.
- Keputusan tidak valid ditolak `400`.
- Pendaftaran `converted` tidak dapat diberi keputusan baru.
- Riwayat keputusan tersimpan jika audit diaktifkan.

**Exclusions:** Pengumuman publik, notifikasi.

**Blocking Questions:** Apakah keputusan dapat diubah?

## WI-BE-404 — Konversi Pendaftar Menjadi Siswa

**Objective:** Membuat data siswa dari pendaftar yang diterima tanpa input ulang penuh.

**Scope:**
- Validasi status `accepted`.
- Pemetaan data pendaftar ke data siswa.
- Pencegahan konversi ganda.
- Penautan `studentId`.

**Sumber:** `API_Contract.md` endpoint 7; `UI_Flow.md` Alur 3.

**Dependencies:** WI-BE-403; WI-BE-201.

**Deliverables:**
- Endpoint konversi.
- Tes konversi ganda dan status salah.
- Dokumentasi field yang dipetakan.

**Acceptance Criteria:**
- Hanya pendaftar `accepted` yang dapat dikonversi.
- Konversi kedua menghasilkan `409`.
- Data siswa dibuat pada sekolah yang benar.
- `studentId` tersimpan pada pendaftaran.

**Exclusions:** Penerbitan NIS/NISN otomatis jika aturannya belum ditetapkan.

**Blocking Questions:** Field yang wajib dilengkapi saat konversi.

## WI-BE-405 — Otorisasi dan Pengujian Modul PSB

**Objective:** Memastikan modul PSB aman dan sesuai kontrak.

**Scope:**
- Otorisasi admin sekolah.
- Isolasi data pendaftar.
- Tes kontrak dan regresi.

**Sumber:** `API_Contract.md`; `UI_Flow.md` Alur 4.

**Dependencies:** WI-BE-401 s.d. WI-BE-404.

**Deliverables:**
- Tes otorisasi.
- Tes kontrak.
- Catatan deviasi.

**Acceptance Criteria:**
- Pengguna lintas sekolah tidak dapat membaca data pendaftar.
- Endpoint publik tidak membocorkan data internal.
- Seluruh endpoint memiliki tes sukses/gagal.

**Exclusions:** Uji penetrasi dan uji beban.

**Blocking Questions:** Kebijakan akses Super Admin.
