# Rencana Sprint

> **Status:** Proposal — belum ada MoM/notulen. Rencana ini disusun dari `README.md` yang telah disetujui dan jawaban klarifikasi pengguna pada 2026-11-09.
>
> Rencana ini **bukan keputusan final**. Urutan, cakupan, dan jumlah sprint dapat berubah setelah MoM tersedia.

## Pendekatan

- Sprint 1 menyiapkan fondasi platform: autentikasi, multi-sekolah, pengguna, peran, dan akses modul.
- Sprint berikutnya dibagi berdasarkan modul pada README.
- Setiap sprint memiliki `README.md`, `MoM.md`, `Technical/UI_Flow.md`, `Technical/API_Contract.md`, dan work item backend/frontend.
- Seluruh kontrak API, stack teknis, dan rincian perilaku yang tidak disebut README ditandai **Proposal** atau **Open**.

## Daftar Sprint

| Sprint | Topik | Fokus Utama | Dependensi | Status |
|---|---|---|---|---|
| 1 | Fondasi Platform Multi-School | Autentikasi, sekolah, katalog modul, pengguna, peran, isolasi tenant | — | Proposal |
| 2 | Master Data Siswa dan Guru | Data induk siswa dan guru | Sprint 1 | Proposal |
| 3 | Jadwal dan Absensi | Jadwal pelajaran/kegiatan dan kehadiran siswa | Sprint 2; master kelas/mapel/tahun ajaran (**Open**) | Proposal |
| 4 | Penerimaan Siswa Baru | Pendaftaran, seleksi, dan konversi calon siswa | Sprint 1, 2 | Proposal |
| 5 | SPP | Tagihan dan pembayaran sekolah | Sprint 2; skema tagihan (**Open**) | Proposal |
| 6 | CBT | Bank soal, ujian berbasis komputer, dan hasil ujian | Sprint 2, 3 | Proposal |
| 7 | eRaport | Pengelolaan dan penyajian hasil belajar | Sprint 2, 3, 6; kebijakan penilaian (**Open**) | Proposal |
| 8 | Assets | Inventaris dan aset sekolah | Sprint 1 | Proposal |

## Cakupan Modul README

Seluruh modul pada README sudah dipetakan:

| Modul README | Sprint |
|---|---|
| Fondasi platform (bukan modul bisnis) | 1 |
| Master Siswa | 2 |
| Master Guru | 2 |
| Jadwal | 3 |
| Absensi | 3 |
| Penerimaan Siswa Baru | 4 |
| SPP | 5 |
| CBT | 6 |
| eRaport | 7 |
| Assets | 8 |

## Pertanyaan Terbuka Lintas Sprint

1. **Master kelas/rombel, mata pelajaran, tahun ajaran/semester, dan guru wali kelas** belum disebut pada README, tetapi diperlukan oleh Jadwal, Absensi, CBT, dan eRaport. Belum ada keputusan.
2. **Stack teknis dan mekanisme autentikasi** belum ditentukan. Kontrak API memakai REST dan base path `/api/v1` sebagai proposal.
3. **Apakah semua modul masuk MVP** atau ada subset prioritas? Rencana ini mengasumsikan seluruh modul README masuk cakupan.
4. **Model paket/layanan platform** (selain modul SPP) belum dijelaskan. README menyebut sistem paket atau pemilihan modul, tetapi mekanisme penagihan platform tidak dirinci.
5. **Kepemilikan akun**: apakah satu akun dapat terhubung ke lebih dari satu sekolah, dan apakah satu akun wali dapat terhubung ke beberapa siswa?
6. **Hak Super Admin** terhadap data operasional sekolah belum ditentukan.
7. **Kebutuhan non-fungsional** (zona waktu, bahasa, format tanggal, retensi data, audit trail) belum ditentukan.
8. **Kanal aplikasi** (web, mobile, atau keduanya) belum ditentukan.

## Catatan Konsistensi

- Dokumen sprint tidak boleh menambah fitur di luar README tanpa label **Proposal**.
- Kontrak API yang belum disetujui tidak boleh dianggap final oleh tim frontend maupun backend.
- Work item yang bergantung pada keputusan terbuka harus ditandai **Blocked** atau **Berisiko**.
