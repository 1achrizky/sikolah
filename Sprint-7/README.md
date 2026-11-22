# eRaport

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui.
> **Increment:** Sprint 7
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 4, 5, dan 7.

## Objective

Menyediakan pengelolaan nilai dan penyajian hasil belajar siswa dalam bentuk rapor digital, sehingga Guru dapat memasukkan nilai, sekolah dapat menghasilkan rapor, dan Siswa/Wali dapat melihat hasil belajar sesuai hak akses.

## Scope

- Pengelolaan komponen nilai (**proposal**).
- Input nilai siswa per mata pelajaran/periode.
- Rekap nilai.
- Pembuatan rapor siswa.
- Publikasi rapor.
- Tampilan rapor untuk Siswa/Wali.
- Isolasi data nilai dan rapor per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul eRaport untuk mengelola dan menyajikan hasil belajar siswa.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.
- Aplikasi terintegrasi antar-modul sesuai kebutuhan.

## Expected Outcome

- Guru dapat memasukkan nilai siswa.
- Sekolah dapat menghasilkan rapor dari data nilai yang tersedia.
- Rapor yang dipublikasikan dapat dilihat Siswa/Wali terkait.
- Siswa/Wali tidak dapat melihat nilai atau rapor siswa lain.
- Nilai dan rapor dari sekolah lain tidak dapat diakses.

## Dependencies and Open Questions

**Dependensi:** Sprint 2 (siswa/guru), Sprint 3 (jadwal/kelas), Sprint 6 (CBT) jika nilai CBT digunakan.

**Open questions:**

- Mata pelajaran, kelas/rombel, tahun ajaran, dan semester belum ada di master data.
- Apa komponen nilai yang digunakan (tugas, ulangan, UTS, UAS, praktik)?
- Bagaimana bobot setiap komponen?
- Skala nilai: 0–100, huruf, atau lainnya?
- Apakah nilai CBT otomatis masuk ke eRaport?
- Siapa yang berwenang memasukkan dan mengubah nilai?
- Apakah ada guru wali kelas dan tanda tangan?
- Apakah rapor perlu PDF/cetak?
- Kapan rapor boleh dipublikasikan?
- Apakah rapor yang sudah dipublikasikan boleh diubah?
- Apakah diperlukan peringkat kelas? Belum disebut README.
- Apakah nilai dapat diimpor?

## Out of Scope

- Peringkat sekolah/kelas — belum disebut README.
- Tanda tangan digital.
- Transkrip kelulusan.
- Analisis pembelajaran lanjutan.
- Impor nilai massal.
- Cetak/PDF — belum diputuskan.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
