# Frontend Work Items — Sprint 7: eRaport

> **Status:** Proposal. Sebagian work item **Blocked** oleh master kelas/mapel/periode dan kebijakan penilaian.
>
> Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-FE-701 — UI Input Nilai

**Objective:** Memungkinkan Guru memasukkan nilai siswa per komponen.

**Scope:**
- Pilih kelas, mapel, dan periode.
- Tabel input nilai.
- Validasi skala nilai.
- Simpan dan state error.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1–2.

**Dependencies:** WI-BE-701; WI-FE-101.

**Deliverables:**
- Halaman input nilai.
- Validasi client.
- Integrasi API.

**Acceptance Criteria:**
- Nilai di luar 0–100 ditolak di client.
- Daftar siswa sesuai kelas/mapel.
- Input tidak hilang saat server gagal.
- Status tersimpan jelas.

**Exclusions:** Impor nilai.

**Blocking Questions:** Kelas/mapel/periode belum ada. **Blocked.**

## WI-FE-702 — UI Rekap Nilai

**Objective:** Menampilkan rekap nilai dan kelengkapan.

**Scope:**
- Filter kelas/mapel/periode.
- Tabel nilai per komponen dan nilai akhir.
- Penanda nilai belum lengkap.
- State kosong/error.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 3.

**Dependencies:** WI-BE-702.

**Deliverables:**
- Halaman rekap.
- Integrasi filter.
- Indikator kelengkapan.

**Acceptance Criteria:**
- Nilai akhir sesuai rekap server.
- Nilai belum lengkap ditandai.
- Siswa/Wali hanya melihat data sendiri.
- State kosong jelas.

**Exclusions:** Ekspor laporan.

**Blocking Questions:** Formula dan pembulatan.

## WI-FE-703 — UI Generate dan Review Rapor

**Objective:** Memungkinkan Admin membuat dan meninjau rapor sebelum publikasi.

**Scope:**
- Pilih kelas/periode.
- Cek kelengkapan nilai.
- Generate rapor.
- Tinjau draft.
- Publikasi.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 4–6.

**Dependencies:** WI-BE-703, WI-BE-704.

**Deliverables:**
- Halaman generate rapor.
- Tampilan draft.
- Aksi publikasi.

**Acceptance Criteria:**
- Generate ditolak jika nilai belum lengkap.
- Draft dapat ditinjau.
- Publikasi meminta konfirmasi.
- Status published tampil jelas.

**Exclusions:** PDF/cetak, tanda tangan.

**Blocking Questions:** Aturan regenerate dan revisi.

## WI-FE-704 — UI Rapor Siswa/Wali

**Objective:** Menampilkan rapor yang sudah dipublikasikan kepada Siswa/Wali.

**Scope:**
- Daftar rapor siswa.
- Detail nilai per mapel.
- State belum tersedia.
- Guard akses.

**Sumber:** `UI_Flow.md` Alur 4; `API_Contract.md` endpoint 7.

**Dependencies:** WI-BE-704.

**Deliverables:**
- Halaman rapor siswa.
- Detail rapor.
- Guard akses.

**Acceptance Criteria:**
- Hanya rapor published yang tampil.
- Siswa/Wali tidak dapat membuka rapor siswa lain.
- State belum tersedia jelas.
- Unduh hanya tampil jika fitur disetujui.

**Exclusions:** PDF/cetak jika belum disetujui.

**Blocking Questions:** Format rapor dan unduhan.

## WI-FE-705 — State, Akses, dan Pengujian

**Objective:** Memastikan alur eRaport konsisten dan aman.

**Scope:**
- Guard halaman berdasarkan peran.
- State loading/empty/error.
- Tes input nilai, rekap, generate, dan publikasi.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-701 s.d. WI-FE-704.

**Deliverables:**
- Guard akses.
- Tes alur.
- Catatan manual test.

**Acceptance Criteria:**
- Siswa/Wali tidak dapat membuka UI input nilai.
- Guru tidak dapat mempublikasikan rapor.
- Tes alur nilai → rapor lulus.

**Exclusions:** Uji end-to-end skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
