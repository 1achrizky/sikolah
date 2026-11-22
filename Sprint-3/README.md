# Jadwal dan Absensi

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui.
> **Increment:** Sprint 3
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 5 dan 7.

## Objective

Menyediakan pengelolaan jadwal pelajaran/kegiatan sekolah dan pencatatan kehadiran siswa, sehingga kehadiran dapat dipantau per jadwal, kelas, dan periode.

## Scope

- Daftar dan tampilan jadwal mingguan.
- Tambah, ubah, dan nonaktifkan jadwal pelajaran/kegiatan.
- Deteksi bentrok jadwal guru/kelas (**proposal**).
- Pencatatan kehadiran siswa per sesi jadwal dan tanggal.
- Rekap kehadiran siswa per periode.
- Akses Guru untuk mencatat kehadiran pada jadwal yang menjadi tanggung jawabnya (**proposal**).
- Akses Siswa/Wali untuk melihat rekap kehadiran (**proposal**).

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Jadwal untuk mengelola jadwal pelajaran dan kegiatan sekolah.
- Aplikasi memiliki modul Absensi untuk mengelola dan memantau kehadiran siswa.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.

## Expected Outcome

- Admin Sekolah dapat menyusun jadwal pelajaran dan kegiatan.
- Guru dapat mencatat kehadiran siswa pada sesi yang relevan.
- Siswa/Wali dapat melihat rekap kehadiran sesuai hak akses.
- Bentrok jadwal terdeteksi sebelum disimpan.
- Kehadiran tidak dapat dicatat ganda untuk siswa, jadwal, dan tanggal yang sama.

## Dependencies and Open Questions

**Dependensi:** Sprint 2 (data siswa dan guru).

**Dependensi yang belum tersedia (blocking):**

- Master kelas/rombel belum ada di README.
- Master mata pelajaran belum ada di README.
- Tahun ajaran/semester belum ada di README.
- Kalender hari libur dan hari efektif belum ada.

**Open questions:**

- Apakah jadwal bersifat mingguan berulang atau per tanggal?
- Apakah absensi dicatat per mata pelajaran, per hari, atau per sesi?
- Siapa yang boleh mencatat dan mengoreksi kehadiran?
- Apakah status kehadiran mencakup hadir, tidak hadir, terlambat, sakit, dan izin?
- Berapa batas waktu koreksi kehadiran?
- Apakah diperlukan notifikasi ke wali siswa? Belum disebut README.
- Apakah kegiatan sekolah menggunakan struktur jadwal yang sama dengan pelajaran?

## Out of Scope

- Nilai dan rapor.
- Perhitungan poin pelanggaran/disiplin.
- Notifikasi otomatis ke wali.
- Integrasi perangkat absensi (RFID, QR, wajah) — belum disebut README.
- Kalender akademik lengkap — belum diputuskan.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
