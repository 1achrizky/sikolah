# Project Overview

## 1. Tentang Aplikasi

Aplikasi ini merupakan platform manajemen sekolah berbasis digital yang membantu sekolah mengelola berbagai aktivitas operasional dan administrasi dalam satu sistem terintegrasi.

Platform ini dirancang agar sekolah dapat menjalankan proses administrasi dengan lebih mudah, terstruktur, dan efisien. Setiap sekolah dapat menggunakan fitur sesuai kebutuhan melalui sistem paket atau pemilihan modul secara terpisah.

Aplikasi menggunakan satu akun untuk mengakses berbagai modul yang tersedia, sehingga pengguna tidak perlu memiliki akun berbeda untuk setiap layanan.

## 2. Latar Belakang

Banyak aktivitas administrasi sekolah masih dilakukan menggunakan aplikasi yang terpisah atau proses manual. Kondisi tersebut dapat menyebabkan data tersebar, pekerjaan berulang, kesulitan dalam pemantauan, dan kurangnya integrasi antarbagian.

Aplikasi ini dikembangkan untuk menyediakan platform terpusat yang dapat membantu sekolah mengelola aktivitas administrasi dan operasional secara lebih praktis.

Dengan sistem yang terintegrasi, data dapat digunakan bersama oleh modul-modul terkait sesuai hak akses masing-masing pengguna.

## 3. Tujuan Aplikasi

Tujuan utama aplikasi ini adalah:

- Menyediakan sistem administrasi sekolah yang terintegrasi.
- Mempermudah pengelolaan data siswa dan guru.
- Membantu sekolah mengelola aktivitas akademik dan administrasi.
- Mempermudah pemantauan pembayaran dan kewajiban siswa.
- Mengurangi proses administrasi manual dan pencatatan berulang.
- Menyediakan sistem yang dapat digunakan oleh banyak sekolah secara terpisah.
- Memberikan fleksibilitas kepada sekolah untuk memilih modul sesuai kebutuhan.

## 4. Pengguna Aplikasi

Aplikasi memiliki beberapa kelompok pengguna dengan kebutuhan dan tanggung jawab yang berbeda.

| Pengguna | Gambaran Penggunaan |
|---|---|
| Super Admin | Mengelola platform secara keseluruhan, termasuk sekolah dan layanan yang tersedia. |
| Admin Sekolah | Mengelola data dan aktivitas administrasi sekolah. |
| Guru | Mengakses informasi dan fitur yang berkaitan dengan kegiatan mengajar. |
| Staf/TU | Mengakses fitur administrasi sekolah sesuai penugasan, tanpa hak kelola pengguna. |
| Siswa | Mengakses informasi akademik dan layanan yang disediakan sekolah. |
| Wali Siswa | Mengakses informasi siswa, pembayaran, dan layanan terkait. |

Hak akses setiap pengguna disesuaikan dengan peran dan kewenangannya di sekolah.

## 5. Modul Aplikasi

Aplikasi dikembangkan menggunakan pendekatan modular. Setiap modul memiliki fungsi tersendiri dan dapat digunakan sesuai kebutuhan sekolah.

| Modul | Deskripsi | Menu |
|---|---|---|
| Absensi | Mengelola dan memantau kehadiran siswa. | [MN5-Absensi](MN5-Absensi/README.md) |
| Jadwal | Mengelola jadwal pelajaran dan kegiatan sekolah. | [MN4-Jadwal](MN4-Jadwal/README.md) |
| Master Siswa | Mengelola data induk siswa. | [MN2-Master-Siswa](MN2-Master-Siswa/README.md) |
| Master Guru | Mengelola data induk guru. | [MN3-Master-Guru](MN3-Master-Guru/README.md) |
| CBT | Menyelenggarakan ujian berbasis komputer, termasuk pengelolaan bank soal. | [MN8-CBT](MN8-CBT/README.md) |
| SPP | Mengelola tagihan dan pembayaran sekolah. | [MN7-SPP](MN7-SPP/README.md) |
| Penerimaan Siswa Baru | Mengelola proses pendaftaran dan penerimaan siswa baru. | [MN6-Penerimaan-Siswa-Baru](MN6-Penerimaan-Siswa-Baru/README.md) |
| eRaport | Mengelola dan menyajikan hasil belajar siswa. | [MN9-eRaport](MN9-eRaport/README.md) |
| Assets | Mengelola data inventaris dan aset sekolah. | [MN10-Assets](MN10-Assets/README.md) |

Daftar modul dapat berkembang mengikuti kebutuhan operasional sekolah.

## 6. Konsep Penggunaan

Aplikasi menggunakan konsep multi-sekolah, yaitu satu platform dapat digunakan oleh banyak sekolah secara bersamaan.

Setiap sekolah memiliki lingkungan data dan pengaturan masing-masing. Pengguna hanya dapat mengakses data sekolah sesuai keanggotaan dan hak akses yang diberikan.

Sekolah dapat menggunakan layanan berdasarkan paket atau modul yang dipilih. Tidak semua sekolah harus menggunakan seluruh modul yang tersedia.

## 7. Prinsip Pengembangan

Pengembangan aplikasi mengikuti beberapa prinsip utama:

- **Modular:** Fitur aplikasi dikelompokkan berdasarkan fungsi dan tanggung jawab masing-masing.
- **Terintegrasi:** Modul dapat menggunakan data bersama sesuai kebutuhan.
- **Multi-School:** Satu platform mendukung banyak sekolah dengan pemisahan data.
- **Scalable:** Sistem dirancang agar dapat dikembangkan seiring bertambahnya pengguna dan kebutuhan.
- **Flexible:** Sekolah dapat memilih layanan sesuai kebutuhan.
- **Secure:** Data dan akses pengguna dilindungi berdasarkan hak akses dan kepemilikan sekolah.

## 8. Struktur Dokumentasi Project

Dokumentasi disusun **berdasarkan menu aplikasi**. Setiap menu memiliki `README.md` dan folder `Sprints/`; sprint berada di dalam menu terkait. Penomoran menu mengikuti urutan pembangunan dan dependensi, bukan urutan sidebar aplikasi.

Setiap menu berisi:

- `README.md` — tujuan menu, pengguna dan peran, daftar fitur, indeks sprint, dan pertanyaan terbuka.
- `Sprints/Sprint_<n>/README.md` — goal, scope, acceptance criteria, dependensi, dan handoff sprint.
- `Sprints/Sprint_<n>/MoM.md` — ringkasan sumber kebutuhan; bukan notulen rapat.

Technical docs (UI Flow, Data Model, API Contract) dan work items **tidak disimpan di tree ini**. Dokumen tersebut akan dibuat ulang oleh agent tech-docs dan WI-builder per sprint.

### Menu Map

| Menu | Direktori | Sprint | Tujuan |
|---|---|---|---|
| Platform Foundation | [MN1-Platform-Foundation](MN1-Platform-Foundation/README.md) | Sprint_1 | Autentikasi, sekolah, katalog modul, pengguna, peran, dan isolasi tenant |
| Master Siswa | [MN2-Master-Siswa](MN2-Master-Siswa/README.md) | Sprint_1 | Data induk siswa |
| Master Guru | [MN3-Master-Guru](MN3-Master-Guru/README.md) | Sprint_1 | Data induk guru |
| Jadwal | [MN4-Jadwal](MN4-Jadwal/README.md) | Sprint_1 | Jadwal pelajaran dan kegiatan sekolah |
| Absensi | [MN5-Absensi](MN5-Absensi/README.md) | Sprint_1 | Pencatatan dan rekap kehadiran siswa |
| Penerimaan Siswa Baru | [MN6-Penerimaan-Siswa-Baru](MN6-Penerimaan-Siswa-Baru/README.md) | Sprint_1 | Pendaftaran, seleksi, dan konversi calon siswa |
| SPP | [MN7-SPP](MN7-SPP/README.md) | Sprint_1 | Tagihan dan pembayaran sekolah |
| CBT | [MN8-CBT](MN8-CBT/README.md) | Sprint_1 | Bank soal dan ujian berbasis komputer |
| eRaport | [MN9-eRaport](MN9-eRaport/README.md) | Sprint_1 | Nilai dan rapor digital |
| Assets | [MN10-Assets](MN10-Assets/README.md) | Sprint_1 | Inventaris dan aset sekolah |

Rencana urutan pembangunan dan dependensi antar-menu ada di [`Sprint-Plan.md`](Sprint-Plan.md).

---

*Dokumen ini merupakan gambaran umum aplikasi dan dapat diperbarui seiring perkembangan kebutuhan serta keputusan project.*