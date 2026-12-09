# MoM Sprint 1 — eRaport (MN9)

> **Sprint path:** `MN9-eRaport/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul eRaport untuk mengelola dan menyajikan hasil belajar siswa.
2. Data siswa dan guru berasal dari modul master data.
3. Modul terkait dapat berbagi data sesuai hak akses.
4. Siswa dan Wali Siswa dapat mengakses informasi akademik/layanan terkait.
5. Data harus terpisah antar-sekolah.

## Keputusan yang Sudah Dikonfirmasi

- Modul eRaport termasuk cakupan aplikasi.
- Data siswa/guru digunakan sebagai referensi.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Nilai disimpan per siswa, mata pelajaran, komponen, dan periode.
- Skala nilai 0–100.
- Rapor memiliki status `draft` dan `published`.
- Rapor dibuat dari data nilai yang sudah lengkap.
- Rapor dipublikasikan oleh Admin Sekolah atau pihak berwenang.
- Siswa/Wali hanya melihat rapor miliknya.
- Nilai CBT dapat dijadikan salah satu komponen jika disetujui.
- Rapor yang sudah dipublikasikan tidak berubah otomatis saat nilai diubah.

## Pertanyaan Terbuka

1. Komponen nilai dan bobotnya?
2. Skala nilai dan pembulatan?
3. Apakah nilai CBT otomatis masuk?
4. Siapa yang boleh input/ubah nilai?
5. Apakah ada guru wali kelas?
6. Apakah rapor perlu PDF/cetak?
7. Kapan rapor dipublikasikan?
8. Apakah rapor yang sudah publish boleh direvisi?
9. Apakah peringkat diperlukan?
10. Bagaimana struktur mata pelajaran dan semester?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Tetapkan struktur nilai dan bobot | Pemilik produk | Open |
| A-02 | Konfirmasi integrasi CBT ke eRaport | Pemilik produk | Open |
| A-03 | Konfirmasi format dan publikasi rapor | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
