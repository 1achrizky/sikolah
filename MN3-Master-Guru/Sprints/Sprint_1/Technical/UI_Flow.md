# UI Flow — Sprint 1 Master Guru (MN3)

> **Status:** Proposal. Layar, tata letak, dan platform (web/mobile) belum
> diputuskan. Dokumen ini menetapkan alur, role, state, dan endpoint yang
> dipakai. Kontrak detail ada di `API_Contract.md`.

## Aktor dan Hak Akses

| Peran | Daftar/Cari | Detail | Tambah | Ubah | Nonaktifkan |
|---|---|---|---|---|---|
| Super Admin | ya (lintas sekolah) | ya | ya | ya | ya |
| Admin Sekolah | ya (sekolahnya) | ya | ya | ya | ya |
| Guru | ya (read-only, proposal) | ya (proposal) | tidak | tidak | tidak |
| Siswa / Wali Siswa | tidak | tidak | tidak | tidak | tidak |

> Hak baca `guru` masih **Open** (Q-MN3-7). Bila tidak disetujui, sembunyikan
> menu Master Guru untuk peran `guru`.

## Penjagaan Akses & Tenant (global)

- **Role:** semua peran.
- **Entry point:** setiap permintaan ke menu Master Guru.
- **Langkah:**
  1. Pastikan sesi valid (`GET /api/v1/auth/me`); jika tidak → arahkan ke login.
  2. Tentukan `schoolId` aktif dari keanggotaan pengguna. Bila pengguna punya
     lebih dari satu sekolah, tampilkan pemilih sekolah (multi-sekolah **Open**).
  3. Periksa peran pada sekolah aktif. Tanpa `admin_sekolah`/`super_admin`
     (dan tanpa izin baca `guru` bila disetujui), sembunyikan aksi tulis dan
     tampilkan state "tidak berwenang".
  4. Setiap request menyertakan `Authorization: Bearer <token>` dan `schoolId`;
     server tetap menegakkan isolasi tenant (mismatch → 404).
- **State:**
  - *loading:* cek sesi/keanggotaan.
  - *error:* 401 → login; 403 → halaman "tidak berwenang".
  - *success:* menu tampil sesuai peran.
- **API:** `GET /api/v1/auth/me` (di luar kontrak MN3, dependensi MN1).

```mermaid
flowchart TD
    A[Buka menu Master Guru] --> B{Sesi valid?}
    B -- tidak --> L[Redirect login]
    B -- ya --> C{Tentukan schoolId aktif}
    C --> D{Peran di sekolah?}
    D -- admin/super --> E[Tampilkan daftar + aksi tulis]
    D -- guru dan izin baca --> F[Tampilkan daftar read-only]
    D -- lainnya --> G[Tidak berwenang]
```

---

## 1. Daftar, Pencarian, Filter, dan Pagination

- **Role:** Super Admin, Admin Sekolah; Guru (read-only, proposal).
- **Entry point:** menu **Master Guru** → halaman daftar.
- **Langkah:**
  1. Muat halaman pertama: `GET /api/v1/teachers?schoolId=<id>&page=1&per_page=20`.
  2. Ketik kata kunci pada kolom cari (debounce) → kirim `search`.
  3. Pilih filter `status` (active/inactive) dan/atau `gender` (male/female).
  4. Ganti halaman / `per_page` → kirim ulang dengan `page`/`per_page` baru.
  5. Tampilkan tabel: Nama, NIP, Jenis Kelamin, Status, Aksi (Detail/Ubah/Nonaktifkan
     sesuai peran).
- **State:**
  - *loading:* skeleton tabel / indikator.
  - *empty:* "Belum ada data guru" + tombol **Tambah Guru** (bila berwenang).
  - *no result:* "Tidak ada guru yang cocok" + reset filter.
  - *error:* 400 (parameter) → tampilkan pesan; 403 → tidak berwenang;
    jaringan → tombol coba lagi.
  - *success:* tabel + `meta.total`, kontrol pagination.
- **API:** `GET /api/v1/teachers` (lihat API_Contract #1).

## 2. Lihat Detail Guru

- **Role:** Super Admin, Admin Sekolah; Guru (proposal).
- **Entry point:** klik baris / tombol **Detail** pada daftar.
- **Langkah:**
  1. Ambil data: `GET /api/v1/teachers?id=<id>&schoolId=<id>`.
  2. Tampilkan Nama, NIP, Jenis Kelamin, Status, tautan akun (`userId`), serta
     `createdAt`/`updatedAt`.
  3. Sediakan tombol **Ubah** dan **Nonaktifkan** hanya untuk peran berwenang.
- **State:**
  - *loading:* skeleton detail.
  - *error:* 404 → "Data guru tidak ditemukan" (termasuk beda sekolah); 403 →
    tidak berwenang; jaringan → coba lagi.
  - *success:* detail lengkap.
- **API:** `GET /api/v1/teachers?id=` (lihat API_Contract #3).

## 3. Tambah Guru

- **Role:** Super Admin, Admin Sekolah.
- **Entry point:** tombol **Tambah Guru** pada halaman daftar.
- **Langkah:**
  1. Buka form (modal/halaman) dengan field: Nama Lengkap, NIP (opsional),
     Jenis Kelamin, Status, Tautan Akun (opsional).
  2. Validasi klien: nama wajib, gender wajib dipilih, NIP maksimum 100.
  3. Kirim `POST /api/v1/teachers?schoolId=<id>` dengan body camelCase.
  4. Sukses → tutup form, tampilkan toast, muat ulang daftar; arahkan ke detail
     bila diinginkan.
- **State:**
  - *idle/editing:* form.
  - *submitting:* tombol nonaktif, spinner.
  - *validation error:* 400 → tandai field dari `details[]`.
  - *conflict:* 409 → pesan "NIP sudah dipakai di sekolah ini" pada field NIP.
  - *error:* 403/404/500 → pesan umum, form tetap terbuka.
  - *success:* 201 → toast "Guru berhasil ditambahkan".
- **API:** `POST /api/v1/teachers?schoolId=` (lihat API_Contract #2).

## 4. Ubah Guru

- **Role:** Super Admin, Admin Sekolah.
- **Entry point:** tombol **Ubah** pada daftar/detail.
- **Langkah:**
  1. Muat data terkini: `GET /api/v1/teachers?id=<id>&schoolId=<id>`.
  2. Form terisi; pengguna mengubah field yang perlu (Nama, NIP, Gender,
     Status, Tautan Akun).
  3. Kirim hanya field yang berubah via `PATCH /api/v1/teachers?id=<id>&schoolId=<id>`.
  4. Sukses → perbarui tampilan daftar/detail + toast.
- **State:**
  - *loading:* memuat data awal.
  - *submitting:* tombol nonaktif.
  - *validation error:* 400 → tandai field.
  - *conflict:* 409 → NIP duplikat.
  - *not found:* 404 → data sudah tidak ada; kembali ke daftar.
  - *success:* 200 → toast "Perubahan disimpan".
- **API:** `GET /api/v1/teachers?id=` (#3), `PATCH /api/v1/teachers?id=` (#4).

## 5. Nonaktifkan Guru

- **Role:** Super Admin, Admin Sekolah.
- **Entry point:** tombol **Nonaktifkan** pada daftar/detail.
- **Langkah:**
  1. Tampilkan dialog konfirmasi: "Nonaktifkan <Nama>? Data tidak akan muncul
     sebagai guru aktif, tetapi jejaknya tetap tersimpan."
  2. Pengguna menekan **Konfirmasi**.
  3. Kirim `DELETE /api/v1/teachers?id=<id>&schoolId=<id>`.
  4. Sukses (204) → hapus baris dari daftar / kembali ke daftar + toast.
- **State:**
  - *confirm:* dialog terbuka; tombol Batal menutup tanpa aksi.
  - *submitting:* tombol nonaktif.
  - *error:* 404 → "Data tidak ditemukan" (termasuk beda sekolah); 403 →
    tidak berwenang; jaringan → coba lagi.
  - *success:* 204 → toast "Guru dinonaktifkan"; daftar diperbarui (data masih
    dapat dilihat lewat filter `status=inactive`).
- **API:** `DELETE /api/v1/teachers?id=` (lihat API_Contract #5).

---

## Verifikasi Konsistensi

| Operasi UI | Endpoint |
|---|---|
| Daftar/cari/filter/pagination | `GET /api/v1/teachers?schoolId=` |
| Detail | `GET /api/v1/teachers?id=` |
| Tambah | `POST /api/v1/teachers?schoolId=` |
| Ubah | `PATCH /api/v1/teachers?id=` |
| Nonaktifkan | `DELETE /api/v1/teachers?id=` |

- Setiap endpoint dipakai minimal satu alur; setiap alur memakai endpoint yang
  ada di `API_Contract.md`.
- Field yang ditampilkan/dikirim (Nama, NIP, Gender, Status, Tautan Akun,
  `createdAt`/`updatedAt`) semuanya ada di `Data_Model.md`.

## Open

- Platform/channel UI (web/mobile) belum diputuskan.
- Apakah `guru` boleh melihat daftar/detail guru lain (Q-MN3-7).
- Perilaku bila guru tertaut ke akun: apakah akun ikut dinonaktifkan (belum
  diputuskan) — tombol nonaktifkan hanya mengubah data guru.
- Multi-sekolah, impor massal, foto/dokumen (Q-MN3-4, Q-MN3-5).
