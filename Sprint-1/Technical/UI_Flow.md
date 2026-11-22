# UI Flow — Sprint 1: Fondasi Platform Multi-School

> **Status:** Proposal. Alur diturunkan dari `../README.md` dan belum diverifikasi melalui MoM.

## Aktor dan Entry Point

| Aktor | Entry Point |
|---|---|
| Semua pengguna | Halaman login |
| Super Admin | Dashboard platform |
| Admin Sekolah | Dashboard sekolah |

## Alur 1 — Login dan Penentuan Konteks

```mermaid
flowchart TD
    A[Pengguna membuka halaman login] --> B[Masukkan email dan password]
    B --> C{Kredensial valid?}
    C -->|Tidak| D[Tampilkan pesan kredensial salah]
    D --> B
    C -->|Ya| E{Akun aktif?}
    E -->|Tidak| F[Tampilkan pesan akun tidak aktif]
    E -->|Ya| G{Punya keanggotaan sekolah?}
    G -->|Tidak, Super Admin| H[Buka dashboard platform]
    G -->|Ya, satu sekolah| I[Gunakan konteks sekolah tersebut]
    G -->|Ya, lebih dari satu| J[Tampilkan pilihan sekolah]
    J --> K[Pengguna memilih sekolah]
    K --> I
    I --> L[Buka dashboard sesuai peran]
    H --> M[Selesai]
    L --> M
```

**Catatan:** Login menggunakan email dan pilihan sekolah adalah **proposal**. Mekanisme final masih Open.

## Alur 2 — Super Admin Membuat Sekolah dan Mengaktifkan Modul

```mermaid
flowchart TD
    A[Super Admin membuka daftar sekolah] --> B[Klik tambah sekolah]
    B --> C[Isi nama sekolah dan data wajib]
    C --> D{Validasi berhasil?}
    D -->|Tidak| E[Tampilkan error per field]
    E --> C
    D -->|Ya| F[Simpan sekolah]
    F --> G[Buka pengaturan modul sekolah]
    G --> H[Pilih modul yang aktif]
    H --> I{Modul valid?}
    I -->|Tidak| J[Tampilkan error]
    J --> H
    I -->|Ya| K[Simpan konfigurasi modul]
    K --> L[Sekolah siap digunakan]
```

## Alur 3 — Admin Sekolah Mengelola Pengguna

```mermaid
flowchart TD
    A[Admin Sekolah membuka daftar pengguna] --> B{Pilih tindakan}
    B -->|Tambah| C[Isi data pengguna dan peran]
    B -->|Ubah| D[Ubah data atau peran pengguna]
    B -->|Nonaktifkan| E[Konfirmasi nonaktifkan pengguna]
    C --> F{Validasi berhasil?}
    D --> F
    F -->|Tidak| G[Tampilkan error]
    G --> C
    F -->|Ya| H[Simpan perubahan]
    H --> I[Tampilkan status berhasil]
    E --> J[Nonaktifkan pengguna]
    J --> I
```

**Aturan yang diusulkan:** Admin Sekolah tidak dapat membuat atau menetapkan peran Super Admin.

## Alur 4 — Penjagaan Akses Antar-Sekolah

```mermaid
flowchart TD
    A[Pengguna membuka halaman modul] --> B{Sesi valid?}
    B -->|Tidak| C[Arahkan ke login]
    B -->|Ya| D{Modul aktif untuk sekolah?}
    D -->|Tidak| E[Tampilkan halaman tidak tersedia]
    D -->|Ya| F{Peran boleh mengakses?}
    F -->|Tidak| G[Tampilkan akses ditolak]
    F -->|Ya| H{Muatan data milik sekolah pengguna?}
    H -->|Tidak| I[Server menolak permintaan]
    H -->|Ya| J[Tampilkan halaman]
```

**Penting:** Pemeriksaan kepemilikan sekolah wajib dilakukan di server. UI hanya membantu, bukan pengaman utama.

## Asumsi dan Pertanyaan Terbuka

- Apakah pengguna dapat berpindah sekolah tanpa logout? **Open.**
- Apakah Super Admin melihat data operasional sekolah? **Open.**
- Apakah ada halaman profil pengguna? **Open.**
- Apakah ada reset password? Belum masuk scope Sprint 1.
- Bagaimana perilaku jika modul dinonaktifkan saat pengguna sedang memakainya? **Open.**
