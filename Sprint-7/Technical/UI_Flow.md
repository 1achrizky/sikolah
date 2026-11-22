# UI Flow — Sprint 7: eRaport

> **Status:** Proposal. Kebijakan penilaian, struktur mapel, dan format rapor belum diputuskan.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Guru | Menu Nilai |
| Admin Sekolah | Menu Rapor |
| Siswa/Wali (proposal) | Menu Rapor Saya |

## Alur 1 — Guru Memasukkan Nilai

```mermaid
flowchart TD
    A[Guru membuka menu nilai] --> B[Pilih kelas, mapel, dan periode]
    B --> C[Muat daftar siswa]
    C --> D[Isi nilai per komponen]
    D --> E[Simpan]
    E --> F{Validasi berhasil?}
    F -->|Tidak| G[Tampilkan error per field]
    G --> D
    F -->|Ya| H[Simpan nilai]
    H --> I{Berhasil?}
    I -->|Tidak| J[Tampilkan error dan pertahankan input]
    J --> H
    I -->|Ya| K[Tampilkan status tersimpan]
```

## Alur 2 — Rekap Nilai

```mermaid
flowchart TD
    A[Pengguna membuka rekap nilai] --> B[Pilih kelas/mapel/periode]
    B --> C{Berhak melihat?}
    C -->|Tidak| D[Tampilkan akses ditolak]
    C -->|Ya| E[Muat rekap]
    E --> F{Data lengkap?}
    F -->|Tidak| G[Tandai nilai yang belum lengkap]
    F -->|Ya| H[Tampilkan rekap]
    G --> H
```

## Alur 3 — Membuat dan Mempublikasikan Rapor

```mermaid
flowchart TD
    A[Admin membuka rapor] --> B[Pilih kelas dan periode]
    B --> C[Cek kelengkapan nilai]
    C --> D{Nilai lengkap?}
    D -->|Tidak| E[Tampilkan daftar nilai belum lengkap]
    D -->|Ya| F[Generate rapor]
    F --> G[Tinjau rapor draft]
    G --> H{Setujui?}
    H -->|Tidak| I[Kembali ke data nilai]
    H -->|Ya| J[Publikasikan rapor]
    J --> K[Tampilkan status published]
```

## Alur 4 — Siswa/Wali Melihat Rapor

```mermaid
flowchart TD
    A[Siswa/Wali membuka rapor] --> B{Berhak melihat siswa?}
    B -->|Tidak| C[Tampilkan akses ditolak]
    B -->|Ya| D{Rapor sudah published?}
    D -->|Tidak| E[Tampilkan status belum tersedia]
    D -->|Ya| F[Tampilkan rapor]
    F --> G{Pilih aksi}
    G -->|Lihat detail| H[Tampilkan nilai per mapel]
    G -->|Unduh| I{Unduh tersedia?}
    I -->|Belum diputuskan| J[Tampilkan informasi]
    I -->|Ya| K[Unduh rapor]
```

## Asumsi dan Pertanyaan Terbuka

- Nilai diinput manual. **Proposal.**
- Integrasi nilai CBT belum diputuskan.
- Format PDF/cetak belum digambarkan sebagai fitur final.
- Guru wali kelas dan tanda tangan belum ada.
- Peringkat tidak digambarkan karena tidak disebut README.
