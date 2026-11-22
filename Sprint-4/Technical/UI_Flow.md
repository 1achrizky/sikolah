# UI Flow — Sprint 4: Penerimaan Siswa Baru

> **Status:** Proposal. Alur pendaftaran publik dan keputusan seleksi belum diverifikasi melalui MoM.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Pendaftar | Halaman pendaftaran publik sekolah |
| Admin Sekolah | Menu Penerimaan Siswa Baru |
| Super Admin (proposal) | Dapat melihat konfigurasi, bukan data pendaftar |

## Alur 1 — Pendaftar Mengirim Formulir

```mermaid
flowchart TD
    A[Pendaftar membuka halaman sekolah] --> B{Sekolah aktif dan pendaftaran dibuka?}
    B -->|Tidak| C[Tampilkan pesan pendaftaran tidak tersedia]
    B -->|Ya| D[Tampilkan formulir]
    D --> E[Isi data calon siswa dan wali]
    E --> F[Kirim]
    F --> G{Validasi client berhasil?}
    G -->|Tidak| H[Tampilkan error per field]
    H --> E
    G -->|Ya| I[Kirim ke server]
    I --> J{Respons server}
    J -->|400 validasi| K[Tampilkan error server]
    K --> E
    J -->|409 duplikat| L[Tampilkan pesan pendaftaran sudah ada]
    J -->|201 sukses| M[Tampilkan nomor pendaftaran]
    J -->|429 terlalu banyak| N[Tampilkan pesan coba lagi nanti]
```

**Catatan:** Nomor pendaftaran dan pengecekan status adalah **proposal**.

## Alur 2 — Admin Meninjau Pendaftar

```mermaid
flowchart TD
    A[Admin membuka daftar pendaftar] --> B[Filter status atau cari nama]
    B --> C[Pilih pendaftar]
    C --> D[Tampilkan detail pendaftaran]
    D --> E{Aksi}
    E -->|Mulai tinjau| F[Ubah status menjadi under_review]
    E -->|Beri keputusan| G[Pilih accepted/rejected/waitlisted]
    E -->|Tutup| B
    F --> D
    G --> H[Isi catatan keputusan]
    H --> I[Simpan keputusan]
    I --> J{Berhasil?}
    J -->|Tidak| K[Tampilkan error]
    K --> H
    J -->|Ya| L[Tampilkan status terbaru]
```

## Alur 3 — Konversi Pendaftar Menjadi Siswa

```mermaid
flowchart TD
    A[Admin membuka pendaftar accepted] --> B[Klik konversi menjadi siswa]
    B --> C{Status accepted?}
    C -->|Tidak| D[Tampilkan pesan status tidak memenuhi]
    C -->|Ya| E[Tampilkan ringkasan data yang akan dibuat]
    E --> F[Konfirmasi]
    F --> G[Server membuat data siswa]
    G --> H{Berhasil?}
    H -->|Tidak| I[Tampilkan error dan pertahankan data]
    H -->|Ya| J[Pendaftaran menjadi converted]
    J --> K[Tampilkan tautan ke data siswa]
```

## Alur 4 — Akses Pendaftar

```mermaid
flowchart TD
    A[Pendaftar ingin melihat status] --> B{Metode akses tersedia?}
    B -->|Belum diputuskan| C[Tampilkan informasi untuk menghubungi sekolah]
```

**Catatan:** Cara pendaftar memeriksa status belum diputuskan. Jangan membuat asumsi autentikasi pendaftar.

## Asumsi dan Pertanyaan Terbuka

- Pendaftaran publik tidak memerlukan akun. **Proposal.**
- Konversi hanya untuk status `accepted`. **Proposal.**
- Formulir dokumen dan biaya belum digambarkan karena belum diputuskan.
- Pengumuman publik belum digambarkan.
