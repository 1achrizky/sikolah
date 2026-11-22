# UI Flow — Sprint 3: Jadwal dan Absensi

> **Status:** Proposal. Sebagian alur bergantung pada master kelas/mapel yang belum diputuskan.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Admin Sekolah | Menu Jadwal, menu Absensi |
| Guru (proposal) | Menu Jadwal Saya, menu Absensi |
| Siswa/Wali (proposal) | Menu Kehadiran |

## Alur 1 — Admin Menyusun Jadwal

```mermaid
flowchart TD
    A[Admin membuka jadwal] --> B[Pilih tampilan mingguan]
    B --> C[Tambah jadwal]
    C --> D[Isi kelas, mapel/kegiatan, guru, hari, waktu]
    D --> E{Field lengkap?}
    E -->|Tidak| F[Tampilkan error validasi]
    F --> D
    E -->|Ya| G{Cek bentrok guru/kelas}
    G -->|Bentrok| H[Tampilkan detail bentrok]
    H --> D
    G -->|Tidak| I[Simpan jadwal]
    I --> J[Tampilkan jadwal pada grid]
```

**Catatan:** Pilihan kelas dan mapel tidak dapat final sebelum master terkait diputuskan.

## Alur 2 — Guru Mencatat Kehadiran

```mermaid
flowchart TD
    A[Guru membuka menu absensi] --> B[Pilih jadwal dan tanggal]
    B --> C{Jadwal milik guru?}
    C -->|Tidak| D[Tampilkan akses ditolak]
    C -->|Ya| E[Tampilkan daftar siswa]
    E --> F[Tandai status kehadiran]
    F --> G{Ada siswa belum ditandai?}
    G -->|Ya| H[Tampilkan peringatan]
    H --> F
    G -->|Tidak| I[Simpan absensi]
    I --> J{Berhasil?}
    J -->|Tidak| K[Tampilkan error dan pertahankan input]
    K --> I
    J -->|Ya| L[Tampilkan ringkasan kehadiran]
```

## Alur 3 — Rekap Kehadiran

```mermaid
flowchart TD
    A[Pengguna membuka rekap] --> B[Pilih siswa dan periode]
    B --> C{Berhak melihat?}
    C -->|Tidak| D[Tampilkan akses ditolak]
    C -->|Ya| E[Muat rekap]
    E --> F{Data tersedia?}
    F -->|Tidak| G[Tampilkan state kosong]
    F -->|Ya| H[Tampilkan ringkasan dan detail]
```

## Alur 4 — Koreksi Kehadiran oleh Admin

```mermaid
flowchart TD
    A[Admin membuka detail absensi] --> B[Pilih catatan siswa]
    B --> C[Ubah status atau catatan]
    C --> D{Dalam batas koreksi?}
    D -->|Tidak| E[Tampilkan pesan batas koreksi]
    D -->|Ya| F[Simpan koreksi]
    F --> G[Tampilkan riwayat perubahan]
```

**Catatan:** Alur koreksi dan batas waktunya masih **Open**.

## Asumsi dan Pertanyaan Terbuka

- Absensi dianggap per sesi jadwal. **Proposal.**
- Guru hanya dapat mengakses jadwal miliknya. **Proposal.**
- Siswa/Wali hanya dapat melihat data sendiri. **Proposal.**
- Belum ada alur hari libur, jadwal pengganti, atau kegiatan mendadak.
- Belum ada alur unggah surat izin/sakit.
