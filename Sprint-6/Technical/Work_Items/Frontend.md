# Frontend Work Items — Sprint 6: CBT

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-FE-601 — UI Bank Soal dan Soal

**Objective:** Memungkinkan Guru/Admin mengelola bank soal.

**Scope:**
- Daftar bank soal.
- Form bank soal.
- Daftar dan form soal.
- Pilihan jawaban dan kunci.
- State loading, empty, error.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1–2.

**Dependencies:** WI-BE-601; WI-FE-101.

**Deliverables:**
- Halaman bank soal.
- Form soal.
- Integrasi API.

**Acceptance Criteria:**
- Bank soal dan soal dapat dibuat/diubah sesuai kontrak.
- Validasi pilihan ganda di client.
- Kunci jawaban hanya tampil pada UI pembuat soal.
- Error server ditampilkan.

**Exclusions:** Impor soal, versioning.

**Blocking Questions:** Jenis soal final.

## WI-FE-602 — Manajemen Ujian

**Objective:** Memungkinkan Guru/Admin membuat dan mempublikasikan ujian.

**Scope:**
- Form ujian.
- Pilih bank soal, kelas, jadwal, durasi.
- Aksi publikasi.
- State draft/published.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 3.

**Dependencies:** WI-BE-602.

**Deliverables:**
- Halaman ujian.
- Form dan aksi publikasi.
- Integrasi API.

**Acceptance Criteria:**
- Ujian valid tersimpan sebagai draft.
- Publikasi tanpa soal menampilkan error.
- Ujian published menampilkan status yang jelas.
- Hanya pembuat/Admin melihat aksi publikasi.

**Exclusions:** Penjadwalan otomatis.

**Blocking Questions:** Kelas/mapel belum tersedia. **Blocked sebagian.**

## WI-FE-603 — UI Pelaksanaan Ujian Siswa

**Objective:** Menyediakan antarmuka ujian yang jelas dan tahan gangguan.

**Scope:**
- Halaman petunjuk.
- Navigasi soal.
- Input jawaban.
- Simpan otomatis/manual.
- Timer.
- Konfirmasi submit.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 4.

**Dependencies:** WI-BE-603.

**Deliverables:**
- Halaman ujian.
- Timer dan indikator jawaban.
- Penanganan error jaringan.

**Acceptance Criteria:**
- Soal tampil tanpa kunci jawaban.
- Jawaban tersimpan dan bertahan saat navigasi.
- Timer mengikuti waktu server.
- Submit meminta konfirmasi.
- Error jaringan tidak menghapus jawaban.

**Exclusions:** Pengawasan, mode offline.

**Blocking Questions:** Pengacakan dan penanganan koneksi terputus.

## WI-FE-604 — UI Penilaian dan Hasil

**Objective:** Menampilkan hasil ujian dan memungkinkan penilaian esai.

**Scope:**
- Daftar hasil.
- Detail jawaban esai.
- Input nilai esai.
- Publikasi hasil.
- Tampilan hasil siswa.

**Sumber:** `UI_Flow.md` Alur 3; `API_Contract.md` endpoint 5.

**Dependencies:** WI-BE-604.

**Deliverables:**
- Halaman hasil.
- Form nilai esai.
- Integrasi API.

**Acceptance Criteria:**
- Guru dapat melihat jawaban esai.
- Nilai esai tersimpan.
- Siswa hanya melihat hasil sendiri.
- Status publikasi jelas.

**Exclusions:** Analisis statistik.

**Blocking Questions:** Kebijakan publikasi hasil.

## WI-FE-605 — State, Akses, dan Pengujian

**Objective:** Memastikan alur CBT konsisten dan aman.

**Scope:**
- Guard halaman berdasarkan peran.
- State loading/empty/error.
- Tes alur bank soal, ujian, dan pelaksanaan.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-601 s.d. WI-FE-604.

**Deliverables:**
- Guard akses.
- Tes alur.
- Catatan manual test.

**Acceptance Criteria:**
- Siswa tidak dapat membuka bank soal.
- Guru tidak dapat membuka UI siswa.
- Tes mulai ujian, simpan jawaban, dan submit lulus.

**Exclusions:** Uji end-to-end skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
