# MoM Sprint 1 — CBT (MN8)

> **Sprint path:** `MN8-CBT/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul CBT untuk ujian berbasis komputer.
2. Modul CBT mencakup pengelolaan bank soal.
3. Data siswa dan guru berasal dari modul master data.
4. Ujian dilaksanakan secara digital.
5. Akses dibatasi berdasarkan peran dan sekolah.

## Keputusan yang Sudah Dikonfirmasi

- Modul CBT termasuk cakupan aplikasi.
- Bank soal termasuk bagian modul CBT.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Jenis soal minimum: pilihan ganda.
- Jenis soal esai didukung dengan penilaian manual.
- Ujian memiliki status `draft`, `published`, dan `closed`.
- Ujian terikat pada bank soal, kelas, dan guru.
- Siswa hanya dapat mengerjakan ujian yang ditugaskan.
- Satu siswa hanya dapat mengumpulkan satu percobaan per ujian, kecuali diatur lain.
- Waktu ujian dihitung di server.
- Kunci jawaban tidak dikirim ke client sebelum ujian dikumpulkan.
- Pilihan ganda dinilai otomatis; esai dinilai manual.
- Hasil hanya terlihat setelah ujian ditutup/dipublikasikan.

## Pertanyaan Terbuka

1. Jenis soal apa yang wajib didukung?
2. Apakah ujian terikat pada jadwal/mapel?
3. Apakah siswa dapat mengulang?
4. Apakah soal diacak?
5. Apakah pengawasan diperlukan?
6. Bagaimana penilaian esai?
7. Kapan hasil ditampilkan?
8. Bagaimana penanganan koneksi terputus?
9. Apakah bank soal dapat dibagikan antar-guru?
10. Apakah bobot soal berbeda?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Tetapkan jenis soal dan penilaian | Pemilik produk | Open |
| A-02 | Konfirmasi aturan percobaan dan waktu | Pemilik produk | Open |
| A-03 | Konfirmasi kebijakan hasil dan pengawasan | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
