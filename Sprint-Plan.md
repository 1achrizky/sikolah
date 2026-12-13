# Rencana Menu dan Sprint

> **Status:** Proposal — belum ada MoM/notulen. Rencana ini disusun dari `README.md` yang telah disetujui dan jawaban klarifikasi pengguna pada 2026-11-09.
>
> Rencana ini **bukan keputusan final**. Urutan, cakupan, dan jumlah sprint per menu dapat berubah setelah MoM tersedia.

## Pendekatan

- Dokumentasi dikelompokkan **berdasarkan menu aplikasi**, bukan berdasarkan nomor sprint.
- Setiap menu memiliki folder `MN<number>-<Menu-Slug>/` dengan `README.md` dan `Sprints/`.
- Sprint dinomori ulang dari `Sprint_1` di dalam masing-masing menu. Sprint berikutnya ditambahkan ke menu yang sama bila cakupannya belum selesai.
- Menu `MN1-Platform-Foundation` menyiapkan fondasi platform: autentikasi, multi-sekolah, pengguna, peran, dan akses modul.
- Menu bisnis mengikuti modul pada `README.md`.
- Technical docs dan work items tidak disimpan di tree ini; akan dibuat ulang oleh agent tech-docs dan WI-builder per sprint.
- Seluruh kontrak API, stack teknis, dan rincian perilaku yang tidak disebut README ditandai **Proposal** atau **Open**.

## Daftar Menu dan Sprint

| Menu | Sprint | Fokus Utama | Dependensi | Status |
|---|---|---|---|---|
| [MN1-Platform-Foundation](MN1-Platform-Foundation/README.md) | Sprint_1 | Autentikasi, sekolah, katalog modul, pengguna, peran, isolasi tenant | — | Planned |
| [MN2-Master-Siswa](MN2-Master-Siswa/README.md) | Sprint_1 | Data induk siswa | MN1 | Planned |
| [MN3-Master-Guru](MN3-Master-Guru/README.md) | Sprint_1 | Data induk guru | MN1 | Planned |
| [MN4-Jadwal](MN4-Jadwal/README.md) | Sprint_1 | Jadwal pelajaran dan kegiatan sekolah | MN2, MN3; master kelas/mapel/tahun ajaran (**Open**) | Planned |
| [MN5-Absensi](MN5-Absensi/README.md) | Sprint_1 | Pencatatan dan rekap kehadiran siswa | MN4, MN2 | Planned |
| [MN6-Penerimaan-Siswa-Baru](MN6-Penerimaan-Siswa-Baru/README.md) | Sprint_1 | Pendaftaran, seleksi, dan konversi calon siswa | MN1, MN2 | Planned |
| [MN7-SPP](MN7-SPP/README.md) | Sprint_1 | Tagihan dan pembayaran sekolah | MN2; skema tagihan (**Open**) | Planned |
| [MN8-CBT](MN8-CBT/README.md) | Sprint_1 | Bank soal, ujian berbasis komputer, dan hasil ujian | MN2, MN3, MN4 | Planned |
| [MN9-eRaport](MN9-eRaport/README.md) | Sprint_1 | Nilai dan rapor digital | MN2, MN3, MN4, MN8; kebijakan penilaian (**Open**) | Planned |
| [MN10-Assets](MN10-Assets/README.md) | Sprint_1 | Inventaris dan aset sekolah | MN1 | Planned |

## Cakupan Modul README

Seluruh modul pada README sudah dipetakan:

| Modul README | Menu |
|---|---|
| Fondasi platform (bukan modul bisnis) | MN1-Platform-Foundation |
| Master Siswa | MN2-Master-Siswa |
| Master Guru | MN3-Master-Guru |
| Jadwal | MN4-Jadwal |
| Absensi | MN5-Absensi |
| Penerimaan Siswa Baru | MN6-Penerimaan-Siswa-Baru |
| SPP | MN7-SPP |
| CBT | MN8-CBT |
| eRaport | MN9-eRaport |
| Assets | MN10-Assets |

## Urutan Pembangunan yang Diusulkan

1. **MN1-Platform-Foundation** — fondasi autentikasi, sekolah, pengguna, peran, dan isolasi tenant.
2. **MN2-Master-Siswa** dan **MN3-Master-Guru** — data induk yang dibutuhkan menu lain.
3. **MN4-Jadwal** — jadwal pelajaran dan kegiatan; menunggu keputusan master kelas/mapel/tahun ajaran.
4. **MN5-Absensi** — kehadiran siswa per sesi jadwal.
5. **MN6-Penerimaan-Siswa-Baru** dan **MN7-SPP** — proses administrasi sekolah.
6. **MN8-CBT** — bank soal dan ujian.
7. **MN9-eRaport** — nilai dan rapor, dapat memakai nilai CBT bila disetujui.
8. **MN10-Assets** — inventaris dan aset sekolah.

Urutan ini dapat berubah setelah prioritas MVP ditetapkan.

## Pertanyaan Terbuka Lintas Menu

1. **Master kelas/rombel, mata pelajaran, tahun ajaran/semester, dan guru wali kelas** belum disebut pada README, tetapi diperlukan oleh Jadwal, Absensi, CBT, dan eRaport. Belum ada keputusan.
2. **Stack teknis dan mekanisme autentikasi** sudah terjawab: Rust/Axum, PostgreSQL 16, bearer token opaque. Kontrak API tersedia di dokumen sprint MN1.
3. **Apakah semua modul masuk MVP** atau ada subset prioritas? Rencana ini mengasumsikan seluruh modul README masuk cakupan.
4. **Model paket/layanan platform** (selain modul SPP) belum dijelaskan. README menyebut sistem paket atau pemilihan modul, tetapi mekanisme penagihan platform tidak dirinci.
5. **Kepemilikan akun**: satu akun terikat satu sekolah; email boleh sama di sekolah berbeda dengan password wajib berbeda (terjawab 2026-12-13). Wali tanpa email tetap dimaster, akun dibuat setelah email diisi. Apakah satu akun wali dapat terhubung ke beberapa siswa masih **Open**.
6. **Hak Super Admin** terhadap data operasional sekolah: boleh penuh, dengan audit log (terjawab 2026-12-13).
7. **Kebutuhan non-fungsional**: audit log sudah diputuskan (aksi ubah/hapus + baca lintas sekolah); retensi audit log, zona waktu, bahasa, dan format tanggal masih **Open**.
8. **Kanal aplikasi** (web, mobile, atau keduanya) belum ditentukan.
9. **Penyedia pengiriman email** untuk undangan aktivasi dan reset password, alamat pengirim, serta masa berlaku token reset (usulan 60 menit) dan token undangan (usulan 7 hari) belum ditentukan.
10. **Peran `staf`** untuk pegawai non-guru sudah diputuskan (2026-12-13), tetapi rincian hak aksesnya per modul belum ada.

## Catatan Konsistensi

- Dokumen menu dan sprint tidak boleh menambah fitur di luar README tanpa label **Proposal**.
- Kontrak API yang belum disetujui tidak boleh dianggap final oleh tim frontend maupun backend.
- Sprint yang bergantung pada keputusan terbuka harus ditandai **Blocked** atau **Berisiko**.
- Nomor menu dan nomor sprint yang sudah dipakai harus dipertahankan agar tautan dari tiket dan work item tidak rusak.
