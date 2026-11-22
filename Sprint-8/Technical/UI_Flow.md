# UI Flow — Sprint 8: Assets

> **Status:** Proposal. Model penugasan, lokasi, dan perawatan aset belum diputuskan.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Admin Sekolah | Menu Assets |
| Guru (proposal) | Menu Aset Saya, mode lihat saja |

## Alur 1 — Mengelola Kategori Aset

```mermaid
flowchart TD
    A[Admin membuka kategori aset] --> B[Tampilkan daftar kategori]
    B --> C{Aksi}
    C -->|Tambah| D[Isi nama dan deskripsi]
    C -->|Ubah| E[Ubah kategori]
    C -->|Hapus| F[Konfirmasi hapus]
    D --> G{Validasi berhasil?}
    E --> G
    G -->|Tidak| H[Tampilkan error]
    H --> D
    G -->|Ya| I[Simpan kategori]
    F --> J{Kategori dipakai aset?}
    J -->|Ya| K[Tolak hapus]
    J -->|Tidak| L[Hapus kategori]
    I --> B
    L --> B
```

## Alur 2 — Menambah dan Mencari Aset

```mermaid
flowchart TD
    A[Admin membuka daftar aset] --> B[Tampilkan aset]
    B --> C{Aksi}
    C -->|Cari/filter| D[Masukkan kode, nama, kategori, status]
    D --> E[Tampilkan hasil]
    E --> B
    C -->|Tambah| F[Isi data aset]
    F --> G{Validasi berhasil?}
    G -->|Tidak| H[Tampilkan error]
    H --> F
    G -->|Ya| I[Simpan aset]
    I --> J[Tampilkan detail aset]
    C -->|Pilih aset| J
```

## Alur 3 — Penugasan dan Pengembalian Aset

```mermaid
flowchart TD
    A[Admin membuka detail aset] --> B{Status aset}
    B -->|available| C[Klik tugaskan]
    B -->|assigned| D[Klik kembalikan]
    C --> E[Pilih pengguna dan catatan]
    E --> F{Validasi berhasil?}
    F -->|Tidak| G[Tampilkan error]
    G --> E
    F -->|Ya| H[Simpan penugasan]
    H --> I[Status menjadi assigned]
    D --> J[Isi kondisi saat dikembalikan]
    J --> K[Simpan pengembalian]
    K --> L[Status menjadi available]
```

## Alur 4 — Memperbarui Kondisi Aset

```mermaid
flowchart TD
    A[Admin membuka detail aset] --> B[Klik ubah kondisi]
    B --> C[Pilih kondisi dan catatan]
    C --> D{Kondisi valid?}
    D -->|Tidak| E[Tampilkan error]
    E --> C
    D -->|Ya| F[Simpan kondisi]
    F --> G[Tampilkan riwayat kondisi]
```

## Alur 5 — Akses Aset

```mermaid
flowchart TD
    A[Pengguna membuka aset] --> B{Peran sesuai?}
    B -->|Tidak| C[Tampilkan akses ditolak]
    B -->|Ya| D{Aset milik sekolah?}
    D -->|Tidak| C
    D -->|Ya| E{Peran boleh mengubah?}
    E -->|Tidak| F[Tampilkan mode lihat saja]
    E -->|Ya| G[Tampilkan aksi kelola]
```

## Asumsi dan Pertanyaan Terbuka

- Aset ditugaskan kepada satu pengguna aktif. **Proposal.**
- Lokasi/ruang belum menjadi master tersendiri.
- Perawatan, penyusutan, dan pengadaan belum digambarkan.
- QR/barcode belum digambarkan.
