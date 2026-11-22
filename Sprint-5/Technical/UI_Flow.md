# UI Flow — Sprint 5: SPP

> **Status:** Proposal. Skema tagihan dan metode pembayaran belum diputuskan.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Admin Sekolah | Menu SPP |
| Siswa/Wali (proposal) | Menu Tagihan Saya |

## Alur 1 — Admin Mengelola Tagihan

```mermaid
flowchart TD
    A[Admin membuka SPP] --> B[Tampilkan daftar tagihan]
    B --> C{Aksi}
    C -->|Cari/filter| D[Tampilkan hasil]
    D --> B
    C -->|Tambah tagihan| E[Pilih siswa dan isi nominal]
    C -->|Pilih tagihan| F[Buka detail tagihan]
    E --> G{Validasi berhasil?}
    G -->|Tidak| H[Tampilkan error]
    H --> E
    G -->|Ya| I[Simpan tagihan]
    I --> J[Tampilkan status tagihan]
    F --> K{Ubah atau batalkan}
    K --> L[Simpan perubahan]
    L --> J
```

## Alur 2 — Mencatat Pembayaran

```mermaid
flowchart TD
    A[Admin membuka detail tagihan] --> B[Klik catat pembayaran]
    B --> C[Isi nominal, tanggal, metode, referensi]
    C --> D{Validasi nominal}
    D -->|Melebihi sisa| E[Tampilkan error]
    E --> C
    D -->|Valid| F[Simpan pembayaran]
    F --> G{Berhasil?}
    G -->|Tidak| H[Tampilkan error dan pertahankan input]
    H --> F
    G -->|Ya| I[Hitung ulang status tagihan]
    I --> J[Tampilkan status lunas/sebagian]
```

**Catatan:** Kelebihan bayar ditolak berdasarkan proposal. Aturan final masih Open.

## Alur 3 — Siswa/Wali Melihat Tagihan

```mermaid
flowchart TD
    A[Siswa/Wali membuka tagihan] --> B{Berhak melihat siswa?}
    B -->|Tidak| C[Tampilkan akses ditolak]
    B -->|Ya| D[Muat daftar tagihan]
    D --> E{Data tersedia?}
    E -->|Tidak| F[Tampilkan state kosong]
    E -->|Ya| G[Tampilkan tagihan dan status]
    G --> H[Pilih tagihan]
    H --> I[Tampilkan detail dan riwayat pembayaran]
```

## Alur 4 — Laporan Tunggakan

```mermaid
flowchart TD
    A[Admin membuka tunggakan] --> B[Pilih periode/kelas]
    B --> C[Muat daftar tunggakan]
    C --> D{Data tersedia?}
    D -->|Tidak| E[Tampilkan state kosong]
    D -->|Ya| F[Tampilkan total dan detail]
    F --> G[Pilih siswa]
    G --> H[Tampilkan tagihan terkait]
```

## Asumsi dan Pertanyaan Terbuka

- Tagihan dibuat manual pada sprint ini. **Proposal.**
- Pembayaran dicatat manual. **Proposal.**
- Kuitansi, diskon, denda, dan pengingat belum digambarkan.
- Belum ada alur pembayaran online.
