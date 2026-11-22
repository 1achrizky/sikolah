# Penerimaan Siswa Baru

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui.
> **Increment:** Sprint 4
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 4, 5, dan 7.

## Objective

Menyediakan proses pendaftaran dan penerimaan siswa baru per sekolah, mulai dari pengajuan pendaftaran, peninjauan oleh sekolah, keputusan penerimaan, hingga konversi calon siswa menjadi data siswa.

## Scope

- Halaman pendaftaran publik per sekolah.
- Pengajuan data calon siswa oleh pendaftar.
- Daftar dan detail pendaftar untuk Admin Sekolah.
- Peninjauan dan keputusan penerimaan.
- Konversi pendaftar yang diterima menjadi data siswa.
- Isolasi data pendaftar per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Penerimaan Siswa Baru.
- Modul mengelola proses pendaftaran dan penerimaan siswa baru.
- Data siswa merupakan data induk yang dapat digunakan modul lain.
- Setiap sekolah memiliki data dan pengaturan sendiri.

## Expected Outcome

- Pendaftar dapat mengirim formulir pendaftaran untuk sekolah yang dituju.
- Admin Sekolah dapat melihat dan meninjau pendaftar sekolahnya.
- Keputusan penerimaan tercatat dengan status yang jelas.
- Pendaftar yang diterima dapat dikonversi menjadi siswa tanpa input ulang seluruh data.
- Pendaftar tidak dapat mengakses data pendaftar lain.

## Dependencies and Open Questions

**Dependensi:** Sprint 1 (sekolah, slug, akses publik), Sprint 2 (data siswa).

**Open questions:**

- Apakah pendaftaran memerlukan akun atau cukup formulir publik?
- Bagaimana pendaftar memeriksa status pendaftarannya?
- Apakah ada periode pendaftaran (tanggal buka/tutup)?
- Apakah ada biaya pendaftaran?
- Dokumen apa yang wajib diunggah?
- Apa kriteria seleksi dan status keputusan yang digunakan?
- Apakah ada pengumuman hasil secara publik?
- Bagaimana menangani pendaftar ganda?
- Apakah pendaftaran perlu verifikasi email/telepon?
- Apakah kuota penerimaan per sekolah/jalur perlu didukung?

## Out of Scope

- Pembayaran biaya pendaftaran.
- Ujian seleksi masuk (CBT) — modul terpisah.
- Pengelolaan dokumen lanjutan dan verifikasi dokumen.
- Integrasi dengan sistem pemerintah.
- Notifikasi email/WhatsApp otomatis — belum disebut README.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
