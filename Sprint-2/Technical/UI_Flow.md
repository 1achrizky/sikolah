# UI Flow — Sprint 2: Master Data Siswa dan Guru

> **Status:** Proposal. Alur diturunkan dari README dan belum diverifikasi melalui MoM.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Admin Sekolah | Menu Master Siswa / Master Guru |
| Guru (proposal) | Menu Master Siswa, mode lihat saja |

## Alur 1 — Daftar dan Pencarian Siswa

```mermaid
flowchart TD
    A[Admin membuka Master Siswa] --> B[Tampilkan daftar siswa]
    B --> C{Aksi pengguna}
    C -->|Cari/filter| D[Masukkan kata kunci atau status]
    D --> E[Tampilkan hasil]
    E --> B
    C -->|Tambah| F[Buka form siswa]
    C -->|Pilih siswa| G[Buka detail siswa]
    C -->|Ubah| H[Buka form ubah]
    C -->|Nonaktifkan| I[Tampilkan konfirmasi]
    I --> J{Konfirmasi?}
    J -->|Ya| K[Nonaktifkan siswa]
    J -->|Tidak| B
    K --> L[Tampilkan status berhasil]
    L --> B
```

## Alur 2 — Tambah/Ubah Siswa

```mermaid
flowchart TD
    A[Buka form siswa] --> B[Isi field wajib]
    B --> C[Simpan]
    C --> D{Validasi client berhasil?}
    D -->|Tidak| E[Tampilkan error per field]
    E --> B
    D -->|Ya| F[Kirim ke server]
    F --> G{Respons server}
    G -->|400 validasi| H[Tampilkan error server]
    H --> B
    G -->|409 duplikat| I[Tampilkan pesan duplikat NIS/NISN]
    I --> B
    G -->|201/200 sukses| J[Kembali ke daftar dengan notifikasi]
    G -->|403/404| K[Tampilkan akses ditolak atau data tidak ditemukan]
```

## Alur 3 — Daftar dan Form Guru

```mermaid
flowchart TD
    A[Admin membuka Master Guru] --> B[Tampilkan daftar guru]
    B --> C{Pilih tindakan}
    C -->|Cari/filter| D[Tampilkan hasil]
    D --> B
    C -->|Tambah| E[Buka form guru]
    C -->|Pilih guru| F[Buka detail guru]
    E --> G[Isi field dan simpan]
    G --> H{Validasi berhasil?}
    H -->|Tidak| I[Tampilkan error]
    I --> G
    H -->|Ya| J[Simpan dan kembali ke daftar]
    F --> K[Ubah atau nonaktifkan]
    K --> J
```

## Alur 4 — Penjagaan Akses

```mermaid
flowchart TD
    A[Pengguna membuka data siswa/guru] --> B{Anggota sekolah?}
    B -->|Tidak| C[Tampilkan akses ditolak]
    B -->|Ya| D{Peran boleh melihat?}
    D -->|Tidak| C
    D -->|Ya| E{Peran boleh mengubah?}
    E -->|Tidak| F[Tampilkan mode lihat saja]
    E -->|Ya| G[Tampilkan aksi tambah/ubah/nonaktifkan]
```

## Asumsi dan Pertanyaan Terbuka

- Guru hanya melihat data siswa, tidak mengubah. **Proposal.**
- Data nonaktif disembunyikan dari daftar default, tetapi dapat difilter. **Proposal.**
- Relasi wali siswa belum digambarkan karena aturannya belum diputuskan.
- Form impor massal belum digambarkan karena belum ada keputusan.
