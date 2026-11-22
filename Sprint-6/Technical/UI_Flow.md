# UI Flow — Sprint 6: CBT

> **Status:** Proposal. Jenis soal, penilaian, dan pengawasan belum diputuskan.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Guru/Admin Sekolah | Menu Bank Soal, menu Ujian |
| Siswa (proposal) | Menu Ujian Saya |
| Guru (proposal) | Menu Hasil Ujian |

## Alur 1 — Membuat Bank Soal dan Ujian

```mermaid
flowchart TD
    A[Guru membuka bank soal] --> B{Bank soal tersedia?}
    B -->|Tidak| C[Buat bank soal]
    B -->|Ya| D[Pilih bank soal]
    C --> D
    D --> E[Tambah soal]
    E --> F{Validasi soal berhasil?}
    F -->|Tidak| G[Tampilkan error]
    G --> E
    F -->|Ya| H[Simpan soal]
    H --> I[Buat ujian dari bank soal]
    I --> J[Atur kelas, jadwal, durasi]
    J --> K{Validasi berhasil?}
    K -->|Tidak| L[Tampilkan error]
    L --> J
    K -->|Ya| M[Simpan sebagai draft]
    M --> N[Publikasikan ujian]
```

## Alur 2 — Siswa Mengerjakan Ujian

```mermaid
flowchart TD
    A[Siswa membuka ujian] --> B{Ujian tersedia dan ditugaskan?}
    B -->|Tidak| C[Tampilkan pesan tidak tersedia]
    B -->|Ya| D{Masih dalam waktu ujian?}
    D -->|Tidak| E[Tampilkan ujian belum/sudah berakhir]
    D -->|Ya| F[Tampilkan petunjuk]
    F --> G[Mulai ujian]
    G --> H[Tampilkan soal]
    H --> I[Siswa menjawab]
    I --> J[Simpan jawaban]
    J --> K{Semua soal terjawab?}
    K -->|Tidak| H
    K -->|Ya| L[Kumpulkan ujian]
    L --> M{Konfirmasi?}
    M -->|Tidak| H
    M -->|Ya| N[Kirim jawaban]
    N --> O{Berhasil?}
    O -->|Tidak| P[Tampilkan error dan opsi coba lagi]
    O -->|Ya| Q[Tampilkan status terkumpul]
```

## Alur 3 — Penilaian dan Hasil

```mermaid
flowchart TD
    A[Guru membuka hasil ujian] --> B{Ujian memiliki esai?}
    B -->|Ya| C[Tampilkan jawaban esai]
    C --> D[Guru memberi nilai]
    D --> E[Simpan nilai]
    B -->|Tidak| F[Hitung nilai otomatis]
    E --> G[Publikasikan hasil]
    F --> G
    G --> H{Siswa boleh melihat?}
    H -->|Ya| I[Siswa melihat hasil]
    H -->|Tidak| J[Tampilkan status menunggu]
```

## Alur 4 — Akses Ujian

```mermaid
flowchart TD
    A[Pengguna membuka ujian] --> B{Peran sesuai?}
    B -->|Tidak| C[Tampilkan akses ditolak]
    B -->|Ya| D{Ujian milik sekolah?}
    D -->|Tidak| C
    D -->|Ya| E{Ujian dipublikasikan?}
    E -->|Tidak| F[Tampilkan hanya untuk pembuat/admin]
    E -->|Ya| G[Tampilkan sesuai peran]
```

## Asumsi dan Pertanyaan Terbuka

- Siswa hanya dapat mengerjakan ujian yang ditugaskan. **Proposal.**
- Satu percobaan per ujian. **Proposal.**
- Waktu dihitung server. **Proposal.**
- Koneksi terputus, pengacakan soal, dan pengawasan belum digambarkan.
- Alur penilaian esai masih Open.
