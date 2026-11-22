# CBT

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui.
> **Increment:** Sprint 6
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 4, 5, dan 7.

## Objective

Menyediakan penyelenggaraan ujian berbasis komputer, termasuk pengelolaan bank soal, pelaksanaan ujian oleh siswa, penyimpanan jawaban, dan penyajian hasil ujian.

## Scope

- Pengelolaan bank soal.
- Pengelolaan soal dan pilihan jawaban.
- Pembuatan dan publikasi ujian.
- Penugasan ujian ke kelas/siswa (**proposal**).
- Pelaksanaan ujian oleh siswa.
- Penyimpanan jawaban dan pengumpulan ujian.
- Penilaian otomatis untuk soal pilihan ganda (**proposal**).
- Penilaian manual untuk soal esai (**proposal**).
- Tampilan hasil ujian.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul CBT untuk menyelenggarakan ujian berbasis komputer.
- Modul CBT termasuk pengelolaan bank soal.
- Data siswa dan guru tersedia dari modul master data.
- Akses dibatasi berdasarkan peran dan sekolah.

## Expected Outcome

- Guru/Admin dapat membuat bank soal dan ujian.
- Ujian yang dipublikasikan dapat diikuti siswa yang ditugaskan.
- Jawaban siswa tersimpan selama ujian dan dapat dikumpulkan.
- Soal pilihan ganda dinilai otomatis.
- Siswa tidak dapat melihat kunci jawaban sebelum ujian selesai.
- Hasil ujian dapat dilihat sesuai hak akses.

## Dependencies and Open Questions

**Dependensi:** Sprint 2 (siswa/guru), Sprint 3 (jadwal dan kelas).

**Open questions:**

- Jenis soal apa yang didukung: pilihan ganda, esai, benar/salah, menjodohkan?
- Apakah ujian terikat pada jadwal dan mata pelajaran?
- Apakah siswa dapat mengulang ujian?
- Apakah waktu ujian dihitung di server?
- Apakah soal dan pilihan jawaban diacak?
- Apakah diperlukan pengawasan (proctoring), kunci browser, atau deteksi pindah tab?
- Bagaimana penilaian esai dan siapa yang menilai?
- Apakah hasil langsung ditampilkan atau menunggu publikasi?
- Apakah bobot soal berbeda-beda?
- Apakah diperlukan bank soal bersama antar-guru?
- Bagaimana penanganan koneksi terputus saat ujian?
- Apakah ujian dapat dijadwalkan tanpa master kelas/mapel?

## Out of Scope

- Pengawasan video/Proctoring.
- Deteksi plagiarisme.
- Ujian adaptif.
- Integrasi dengan aplikasi pihak ketiga.
- Analisis butir soal lanjutan.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
