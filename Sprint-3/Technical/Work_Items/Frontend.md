# Frontend Work Items — Sprint 3: Jadwal dan Absensi

> **Status:** Proposal. Sebagian work item **Blocked** oleh master kelas/mapel yang belum ada.
>
> Kontrak acuan: [`../API_Contract.md`](../API_Contract.md). Alur acuan: [`../UI_Flow.md`](../UI_Flow.md).

## WI-FE-301 — Tampilan Jadwal Mingguan

**Objective:** Menampilkan jadwal dalam tampilan mingguan yang dapat difilter.

**Scope:**
- Grid/list jadwal per minggu.
- Filter kelas, guru, dan tipe jadwal.
- Navigasi periode.
- State loading, empty, error.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 1.

**Dependencies:** WI-BE-301; WI-FE-101.

**Deliverables:**
- Halaman jadwal.
- Integrasi filter dan periode.
- State kosong/error.

**Acceptance Criteria:**
- Jadwal tampil pada hari dan jam yang benar.
- Filter mengirim query sesuai kontrak.
- State kosong dibedakan dari error.
- Data sekolah lain tidak tampil.

**Exclusions:** Drag-and-drop jadwal, kalender akademik.

**Blocking Questions:** Struktur kelas/mapel. **Blocked.**

## WI-FE-302 — Form Jadwal

**Objective:** Menyediakan form tambah/ubah jadwal dengan validasi bentrok dari server.

**Scope:**
- Form field sesuai kontrak.
- Validasi waktu dan field wajib.
- Penanganan `409` bentrok.
- Konfirmasi nonaktifkan.

**Sumber:** `UI_Flow.md` Alur 1; `API_Contract.md` endpoint 2–3.

**Dependencies:** WI-BE-301.

**Deliverables:**
- Form jadwal.
- Dialog konfirmasi.
- Penanganan error bentrok.

**Acceptance Criteria:**
- Waktu selesai sebelum waktu mulai ditolak di client.
- Bentrok dari server ditampilkan dengan detail.
- Form ubah memuat data yang benar.
- Nonaktifkan memperbarui tampilan.

**Exclusions:** Penjadwalan otomatis.

**Blocking Questions:** Field final jadwal. **Blocked.**

## WI-FE-303 — Input Kehadiran

**Objective:** Memungkinkan Guru mencatat kehadiran siswa per sesi.

**Scope:**
- Pilih jadwal dan tanggal.
- Daftar siswa dengan pilihan status.
- Peringatan siswa belum ditandai.
- Simpan bulk dan pertahankan input saat gagal.

**Sumber:** `UI_Flow.md` Alur 2; `API_Contract.md` endpoint 4–5.

**Dependencies:** WI-BE-302.

**Deliverables:**
- Halaman input kehadiran.
- Validasi kelengkapan.
- Penanganan error simpan.

**Acceptance Criteria:**
- Hanya jadwal milik guru yang dapat dipilih.
- Siswa tanpa status diberi peringatan.
- Input tidak hilang saat server gagal.
- Simpan berhasil menampilkan ringkasan.

**Exclusions:** Absensi via perangkat keras, notifikasi wali.

**Blocking Questions:** Model absensi per sesi/hari.

## WI-FE-304 — Rekap dan Koreksi Kehadiran

**Objective:** Menampilkan rekap kehadiran dan menyediakan koreksi bagi yang berwenang.

**Scope:**
- Filter siswa/kelas/periode.
- Ringkasan dan detail kehadiran.
- Form koreksi.
- State kosong dan error.

**Sumber:** `UI_Flow.md` Alur 3–4; `API_Contract.md` endpoint 6–7.

**Dependencies:** WI-BE-303.

**Deliverables:**
- Halaman rekap.
- Aksi koreksi dengan konfirmasi.
- Integrasi API.

**Acceptance Criteria:**
- Angka rekap sesuai detail.
- Pengguna tidak berwenang tidak melihat aksi koreksi.
- Periode tidak valid menampilkan pesan.
- State kosong jelas.

**Exclusions:** Ekspor laporan, poin pelanggaran.

**Blocking Questions:** Batas koreksi dan akses Siswa/Wali.

## WI-FE-305 — State, Akses, dan Pengujian

**Objective:** Memastikan alur jadwal/absensi konsisten dan sesuai peran.

**Scope:**
- Guard halaman berdasarkan peran.
- Penanganan loading/empty/error.
- Tes alur utama.

**Sumber:** `UI_Flow.md`; `API_Contract.md`.

**Dependencies:** WI-FE-301 s.d. WI-FE-304.

**Deliverables:**
- Guard halaman.
- Tes komponen/alur.
- Catatan manual test.

**Acceptance Criteria:**
- Siswa/Wali tidak melihat aksi mutasi.
- Guru tidak dapat membuka form jadwal.
- Tes input kehadiran dan rekap lulus.

**Exclusions:** Uji end-to-end skala penuh.

**Blocking Questions:** Stack frontend dan tool pengujian belum ditentukan.
