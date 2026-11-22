# Backend Work Items — Sprint 7: eRaport

> **Status:** Proposal. Sebagian work item **Blocked** oleh master kelas/mapel/periode dan kebijakan penilaian.
>
> Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-701 — Komponen Nilai dan Input Nilai

**Objective:** Menyediakan komponen nilai dan penyimpanan nilai siswa.

**Scope:**
- CRUD komponen nilai.
- Input nilai per siswa/komponen.
- Validasi skala nilai dan kewenangan guru.
- Pencegahan perubahan setelah rapor dipublikasikan.

**Sumber:** `API_Contract.md` endpoint 1–2; `UI_Flow.md` Alur 1.

**Dependencies:** Sprint 2, Sprint 3; master kelas/mapel/periode (**Blocked**).

**Deliverables:**
- Endpoint komponen dan nilai.
- Validasi.
- Tes input dan otorisasi.

**Acceptance Criteria:**
- Nilai di luar 0–100 ditolak `400`.
- Guru tidak dapat mengisi kelas/mapel yang bukan kewenangannya.
- Nilai tersimpan dan dapat dibaca kembali.
- Perubahan nilai pada rapor published ditolak `409`.

**Exclusions:** Impor nilai, integrasi CBT otomatis.

**Blocking Questions:** Struktur kelas/mapel/periode dan bobot.

## WI-BE-702 — Rekap dan Perhitungan Nilai

**Objective:** Menghitung nilai akhir dan menyajikan rekap nilai.

**Scope:**
- Agregasi nilai per komponen.
- Perhitungan nilai akhir sesuai bobot.
- Penanda kelengkapan nilai.
- Akses rekap sesuai peran.

**Sumber:** `API_Contract.md` endpoint 3; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-701.

**Deliverables:**
- Endpoint rekap.
- Logika perhitungan.
- Tes perhitungan dan akses.

**Acceptance Criteria:**
- Nilai akhir sesuai bobot yang disetujui.
- `isComplete` benar hanya jika seluruh komponen wajib terisi.
- Siswa/Wali hanya melihat nilai sendiri.
- Angka rekap konsisten dengan detail.

**Exclusions:** Peringkat dan analisis statistik.

**Blocking Questions:** Formula bobot dan pembulatan.

## WI-BE-703 — Generate Rapor

**Objective:** Membuat rapor dari data nilai yang lengkap.

**Scope:**
- Generate per siswa/kelas/periode.
- Snapshot nilai.
- Validasi kelengkapan.
- Pencegahan duplikasi.

**Sumber:** `API_Contract.md` endpoint 4; `UI_Flow.md` Alur 3.

**Dependencies:** WI-BE-702.

**Deliverables:**
- Endpoint generate.
- Struktur snapshot.
- Tes nilai belum lengkap dan duplikasi.

**Acceptance Criteria:**
- Rapor dibuat hanya jika nilai lengkap.
- Snapshot tidak berubah saat nilai sumber diubah.
- Duplikasi rapor untuk periode sama ditolak atau mengikuti aturan regenerate.
- Rapor tersimpan sebagai `draft`.

**Exclusions:** PDF/cetak, tanda tangan digital.

**Blocking Questions:** Aturan regenerate dan nilai belum lengkap.

## WI-BE-704 — Publikasi dan Akses Rapor

**Objective:** Mempublikasikan rapor dan membatasi akses sesuai peran.

**Scope:**
- Publikasi rapor.
- Daftar/detail rapor.
- Akses Siswa/Wali terkait.
- Pencegahan akses lintas sekolah/siswa.

**Sumber:** `API_Contract.md` endpoint 5–7; `UI_Flow.md` Alur 4.

**Dependencies:** WI-BE-703.

**Deliverables:**
- Endpoint publikasi dan rapor siswa.
- Guard akses.
- Tes publikasi dan isolasi.

**Acceptance Criteria:**
- Rapor `draft` tidak terlihat oleh siswa/wali.
- Publikasi mencatat status dan waktu.
- Siswa/wali tidak dapat melihat rapor siswa lain.
- Pengguna lintas sekolah ditolak.

**Exclusions:** Pembatalan publikasi dan revisi.

**Blocking Questions:** Apakah publikasi dapat dibatalkan/direvisi.

## WI-BE-705 — Pengujian dan Konsistensi Data

**Objective:** Memastikan data nilai dan rapor konsisten serta sesuai kontrak.

**Scope:**
- Tes kontrak.
- Tes konsistensi nilai → rekap → rapor.
- Seed data.
- Dokumentasi deviasi.

**Sumber:** `API_Contract.md`.

**Dependencies:** WI-BE-701 s.d. WI-BE-704.

**Deliverables:**
- Suite tes kontrak.
- Data seed.
- Catatan deviasi.

**Acceptance Criteria:**
- Seluruh endpoint memiliki tes sukses/gagal.
- Nilai akhir pada rapor sama dengan rekap saat generate.
- Perubahan nilai setelah publish tidak mengubah rapor.
- Deviasi kontrak terdokumentasi.

**Exclusions:** Uji beban.

**Blocking Questions:** Stack pengujian belum ditentukan.
