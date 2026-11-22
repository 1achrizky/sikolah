# Backend Work Items — Sprint 6: CBT

> **Status:** Proposal. Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-601 — Bank Soal dan Soal

**Objective:** Menyediakan pengelolaan bank soal dan soal.

**Scope:**
- CRUD bank soal.
- CRUD soal dan pilihan jawaban.
- Validasi tipe soal dan kunci jawaban.
- Pencegahan perubahan soal yang dipakai ujian aktif.

**Sumber:** `API_Contract.md` endpoint 1–2; `UI_Flow.md` Alur 1.

**Dependencies:** Sprint 1, Sprint 2.

**Deliverables:**
- Endpoint bank soal dan soal.
- Validasi soal.
- Tes kunci jawaban tidak bocor ke endpoint siswa.

**Acceptance Criteria:**
- Bank soal dan soal dapat dibuat oleh Guru/Admin.
- Pilihan ganda tanpa tepat satu jawaban benar ditolak.
- Soal dari bank soal sekolah lain tidak dapat diakses.
- Kunci jawaban tidak muncul pada respons siswa.

**Exclusions:** Versioning soal, analisis butir soal.

**Blocking Questions:** Jenis soal final dan aturan bobot.

## WI-BE-602 — Manajemen dan Publikasi Ujian

**Objective:** Menyediakan pembuatan dan publikasi ujian.

**Scope:**
- CRUD ujian.
- Validasi jadwal dan bank soal.
- Publikasi ujian.
- Penugasan ke kelas/siswa.

**Sumber:** `API_Contract.md` endpoint 3; `UI_Flow.md` Alur 1.

**Dependencies:** WI-BE-601; Sprint 3 (kelas/jadwal).

**Deliverables:**
- Endpoint ujian.
- Aturan status.
- Tes publikasi dan validasi.

**Acceptance Criteria:**
- Ujian valid tersimpan sebagai `draft`.
- Publikasi tanpa soal ditolak `400`.
- Ujian yang sudah dipublikasikan tidak dapat diubah strukturnya.
- Hanya pembuat/Admin yang dapat mempublikasikan.

**Exclusions:** Penjadwalan otomatis, integrasi kalender.

**Blocking Questions:** Struktur kelas/mapel. **Blocked sebagian.**

## WI-BE-603 — Pelaksanaan Ujian dan Penyimpanan Jawaban

**Objective:** Memungkinkan siswa mengerjakan ujian dan menyimpan jawaban.

**Scope:**
- Mulai percobaan.
- Menyajikan soal tanpa kunci jawaban.
- Simpan jawaban berulang.
- Kumpulkan ujian.
- Pemeriksaan waktu di server.

**Sumber:** `API_Contract.md` endpoint 4; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-602.

**Deliverables:**
- Endpoint percobaan dan jawaban.
- Aturan waktu.
- Tes akses tidak sah dan submit ganda.

**Acceptance Criteria:**
- Siswa tidak dapat memulai di luar periode.
- Respons soal tidak memuat kunci jawaban.
- Jawaban terakhir tersimpan.
- Submit mengubah status dan menolak perubahan jawaban.
- Siswa lain tidak dapat mengakses percobaan.

**Exclusions:** Pengawasan, pengacakan, mode offline.

**Blocking Questions:** Percobaan ulang dan penanganan koneksi terputus.

## WI-BE-604 — Penilaian dan Hasil

**Objective:** Menghitung nilai dan menyajikan hasil ujian.

**Scope:**
- Penilaian otomatis pilihan ganda.
- Penyimpanan nilai esai.
- Publikasi hasil.
- Akses hasil sesuai peran.

**Sumber:** `API_Contract.md` endpoint 5; `UI_Flow.md` Alur 3.

**Dependencies:** WI-BE-603.

**Deliverables:**
- Logika penilaian.
- Endpoint hasil.
- Tes perhitungan dan akses.

**Acceptance Criteria:**
- Nilai pilihan ganda dihitung dari jawaban benar dan bobot.
- Nilai esai dapat diisi manual.
- Siswa hanya melihat hasil sendiri.
- Hasil tidak tampil sebelum aturan publikasi terpenuhi.

**Exclusions:** Analisis statistik, remedial otomatis.

**Blocking Questions:** Kapan hasil dipublikasikan dan bagaimana pembulatan.

## WI-BE-605 — Otorisasi dan Pengujian CBT

**Objective:** Memastikan CBT aman dan sesuai kontrak.

**Scope:**
- Otorisasi Guru/Admin/Siswa.
- Isolasi bank soal, ujian, dan percobaan.
- Tes kontrak dan regresi.

**Sumber:** `API_Contract.md`; `UI_Flow.md` Alur 4.

**Dependencies:** WI-BE-601 s.d. WI-BE-604.

**Deliverables:**
- Guard otorisasi.
- Tes akses lintas sekolah dan lintas siswa.
- Catatan deviasi.

**Acceptance Criteria:**
- Siswa tidak dapat mengakses bank soal.
- Guru tidak dapat mengubah ujian guru lain jika aturan melarang.
- Pengguna lintas sekolah ditolak.
- Seluruh endpoint memiliki tes sukses/gagal.

**Exclusions:** Uji penetrasi dan uji beban.

**Blocking Questions:** Aturan kepemilikan bank soal/ujian.
