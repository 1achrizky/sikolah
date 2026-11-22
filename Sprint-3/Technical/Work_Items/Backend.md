# Backend Work Items — Sprint 3: Jadwal dan Absensi

> **Status:** Proposal. Sebagian work item **Blocked** oleh master kelas/mapel/tahun ajaran yang belum ada.
>
> Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-BE-301 — CRUD Jadwal dan Deteksi Bentrok

**Objective:** Menyediakan pengelolaan jadwal pelajaran/kegiatan dengan validasi bentrok.

**Scope:**
- Daftar dan tampilan jadwal per periode.
- Tambah, ubah, dan nonaktifkan jadwal.
- Validasi waktu dan periode berlaku.
- Deteksi bentrok guru/kelas.

**Sumber:** `API_Contract.md` endpoint 1–3; `UI_Flow.md` Alur 1.

**Dependencies:** Sprint 1, Sprint 2; master kelas/mapel (**Blocked**).

**Deliverables:**
- Endpoint jadwal.
- Algoritma deteksi bentrok.
- Tes validasi dan bentrok.

**Acceptance Criteria:**
- Jadwal dengan waktu tidak valid ditolak `400`.
- Bentrok guru/kelas pada hari dan jam yang sama ditolak `409`.
- Jadwal nonaktif tidak muncul pada tampilan default.
- Data jadwal sekolah lain tidak dapat diakses.

**Exclusions:** Kalender hari libur, jadwal pengganti, ruang kelas.

**Blocking Questions:** Struktur kelas, mapel, dan tahun ajaran belum ada. **Blocked.**

## WI-BE-302 — Pencatatan Kehadiran

**Objective:** Menyediakan penyimpanan kehadiran siswa per sesi jadwal dan tanggal.

**Scope:**
- Simpan kehadiran secara bulk.
- Validasi siswa terhadap kelas jadwal.
- Idempotensi atau aturan timpa.
- Validasi status kehadiran.

**Sumber:** `API_Contract.md` endpoint 4–5; `UI_Flow.md` Alur 2.

**Dependencies:** WI-BE-301; data siswa Sprint 2.

**Deliverables:**
- Endpoint simpan kehadiran.
- Tes duplikasi, status tidak valid, dan siswa lintas sekolah.
- Aturan simpan ulang yang terdokumentasi.

**Acceptance Criteria:**
- Kehadiran tersimpan untuk seluruh siswa dalam satu request.
- Siswa duplikat dalam request ditolak `400`.
- Catatan ganda untuk siswa/jadwal/tanggal yang sama ditangani sesuai aturan.
- Guru tidak dapat menyimpan untuk jadwal milik guru lain.

**Exclusions:** Notifikasi ke wali, unggah surat izin.

**Blocking Questions:** Simpan ulang menimpa atau membuat revisi?

## WI-BE-303 — Rekap dan Koreksi Kehadiran

**Objective:** Menyediakan rekap kehadiran per siswa/kelas/periode dan koreksi catatan.

**Scope:**
- Agregasi status kehadiran.
- Filter periode dan siswa/kelas.
- Koreksi catatan oleh pihak berwenang.
- Konsistensi rekap dengan detail.

**Sumber:** `API_Contract.md` endpoint 6–7; `UI_Flow.md` Alur 3–4.

**Dependencies:** WI-BE-302.

**Deliverables:**
- Endpoint rekap dan koreksi.
- Tes konsistensi agregasi.
- Aturan koreksi.

**Acceptance Criteria:**
- Total rekap sama dengan jumlah detail pada periode yang sama.
- Periode tidak valid ditolak `400`.
- Koreksi oleh pihak tidak berwenang ditolak `403`.
- Perubahan koreksi tercatat jika audit diaktifkan.

**Exclusions:** Poin pelanggaran, laporan lintas sekolah.

**Blocking Questions:** Batas waktu koreksi dan kebutuhan audit.

## WI-BE-304 — Otorisasi Jadwal dan Kehadiran

**Objective:** Memastikan akses jadwal/kehadiran sesuai peran dan kepemilikan.

**Scope:**
- Admin Sekolah: kelola jadwal dan koreksi.
- Guru: jadwal dan kehadiran miliknya.
- Siswa/Wali: data sendiri (jika disetujui).
- Penolakan lintas sekolah.

**Sumber:** `API_Contract.md`; `UI_Flow.md` Alur 2–3.

**Dependencies:** WI-BE-301 s.d. WI-BE-303.

**Deliverables:**
- Guard kepemilikan jadwal dan siswa.
- Tes otorisasi.

**Acceptance Criteria:**
- Guru tidak dapat mengubah jadwal.
- Guru tidak dapat mencatat kehadiran jadwal guru lain.
- Siswa/Wali tidak dapat melihat data siswa lain.
- Pengguna lintas sekolah ditolak.

**Exclusions:** Kustomisasi peran.

**Blocking Questions:** Apakah Siswa/Wali boleh melihat rekap?

## WI-BE-305 — Pengujian Kontrak dan Data Uji

**Objective:** Memastikan endpoint jadwal/absensi sesuai kontrak dan siap diintegrasikan.

**Scope:**
- Tes kontrak seluruh endpoint.
- Seed jadwal dan kehadiran.
- Dokumentasi perbedaan kontrak.

**Sumber:** `API_Contract.md`.

**Dependencies:** WI-BE-301 s.d. WI-BE-304.

**Deliverables:**
- Suite tes kontrak.
- Data seed.
- Catatan deviasi.

**Acceptance Criteria:**
- Seluruh endpoint memiliki tes sukses/gagal.
- Format respons konsisten.
- Deviasi kontrak terdokumentasi.

**Exclusions:** Uji beban.

**Blocking Questions:** Stack pengujian belum ditentukan.
