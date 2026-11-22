# Master Data Siswa dan Guru

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui.
> **Increment:** Sprint 2
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 4, 5, dan 7.

## Objective

Menyediakan data induk siswa dan guru yang terpusat, dapat dicari, dan dapat digunakan kembali oleh modul lain sesuai hak akses sekolah.

## Scope

- Daftar, pencarian, filter, dan pagination data siswa.
- Tambah, lihat detail, ubah, dan nonaktifkan data siswa.
- Daftar, pencarian, filter, dan pagination data guru.
- Tambah, lihat detail, ubah, dan nonaktifkan data guru.
- Validasi data wajib dan duplikasi nomor identitas.
- Penautan data siswa/guru ke akun pengguna sekolah (**proposal**).
- Isolasi data per sekolah pada seluruh endpoint.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Master Siswa dan Master Guru.
- Data siswa dan guru merupakan data induk yang dapat digunakan modul terkait.
- Akses data dibatasi berdasarkan peran dan keanggotaan sekolah.
- Admin Sekolah mengelola data dan aktivitas administrasi sekolah.

## Expected Outcome

- Admin Sekolah dapat mengelola data siswa dan guru di sekolahnya.
- Data siswa/guru dari sekolah lain tidak dapat diakses.
- Pencarian dan filter membantu menemukan data tanpa memuat seluruh daftar.
- Data yang dinonaktifkan tidak muncul sebagai data aktif, tetapi jejaknya tetap tersimpan.
- Modul lain dapat merujuk data siswa/guru melalui identifier yang stabil.

## Dependencies and Open Questions

**Dependensi:** Sprint 1 (autentikasi, peran, isolasi tenant).

**Open questions:**

- Field wajib dan opsional siswa/guru belum ditentukan.
- Apakah NIS, NISN, dan NIP wajib, unik, dan unik per sekolah atau global?
- Apakah data siswa perlu terhubung ke kelas/rombel? Master kelas belum ada di README.
- Apakah data guru perlu terhubung ke mata pelajaran? Master mata pelajaran belum ada.
- Apakah wali siswa dihubungkan ke satu atau banyak siswa?
- Apakah diperlukan impor massal? Belum disebut README.
- Apakah foto, dokumen, dan alamat diperlukan?
- Apakah penghapusan menggunakan nonaktifkan atau hapus permanen?
- Apakah Guru boleh melihat data siswa, atau hanya Admin Sekolah?

## Out of Scope

- Jadwal, absensi, nilai, dan ujian.
- Master kelas/rombel, mata pelajaran, dan tahun ajaran — belum diputuskan.
- Impor massal dan integrasi pihak ketiga.
- Manajemen akun wali siswa secara khusus.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
