# UI Flow — Sprint 1 (MN2 Master Siswa)

> **Status:** Proposal. Belum ada MoM/notulen. Alur diturunkan dari
> `MN2-Master-Siswa/README.md`, `Sprints/Sprint_1/README.md`, dan `MoM.md`.
> Semua endpoint yang dirujuk ada di `API_Contract.md`; semua field yang
> ditampilkan ada di `Data_Model.md`.
>
> **Hak akses (proposal, Q-MN2-7 Open):**
> - `admin_sekolah` / `super_admin`: lihat + tambah + ubah + nonaktifkan.
> - `guru`: lihat daftar & detail saja (read-only).
> - `siswa` / `wali_siswa`: belum diberi akses pada sprint ini (**Open**).

## Peta Navigasi

```mermaid
flowchart TD
    A[Menu Master Siswa] --> B[Daftar Siswa]
    B -->|Tambah| C[Form Tambah Siswa]
    B -->|Klik baris| D[Detail Siswa]
    C -->|Simpan sukses| D
    D -->|Ubah| E[Form Ubah Siswa]
    E -->|Simpan sukses| D
    D -->|Nonaktifkan| F[Dialog Konfirmasi]
    F -->|Ya| B
    B -->|Filter/Pencarian/Halaman| B
```

## 1. Daftar, Pencarian, Filter, dan Pagination Siswa

- **Role:** `admin_sekolah`, `super_admin` (penuh); `guru` (read-only, tanpa
  tombol Tambah/Ubah/Nonaktifkan).
- **Entry point:** Menu **Master Siswa** → halaman Daftar Siswa. Sekolah aktif
  diambil dari konteks pengguna (anggota sekolah).
- **Steps:**
  1. Halaman memuat daftar siswa sekolah aktif dengan `page=1`, `per_page=20`.
  2. Pengguna mengetik kata kunci pada kolom pencarian (nama/NIS/NISN) →
     kirim `search`.
  3. Pengguna memilih filter `gender` dan/atau `status` (Aktif/Nonaktif).
  4. Pengguna berpindah halaman lewat kontrol pagination (`page`).
  5. Klik baris siswa → buka **Detail Siswa**.
  6. (Admin) Klik **Tambah Siswa** → buka **Form Tambah Siswa**.
- **States:**
  - **loading:** skeleton/indikator tabel saat request berjalan.
  - **empty:** "Belum ada data siswa" + tombol Tambah (admin).
  - **empty (hasil filter):** "Tidak ada siswa yang cocok" + aksi reset filter.
  - **error:** pesan gagal memuat + tombol Coba lagi. `403` → tampilkan
    "Anda tidak memiliki akses ke sekolah ini"; `401` → arahkan login ulang.
  - **success:** tabel terisi; `meta.total` dipakai untuk pagination.
- **API:** `GET /api/v1/students?schoolId=&page=&per_page=&search=&gender=&status=`

## 2. Tambah Siswa

- **Role:** `admin_sekolah`, `super_admin` (guru tidak melihat tombol).
- **Entry point:** tombol **Tambah Siswa** di halaman Daftar Siswa.
- **Steps:**
  1. Form kosong tampil. Field: Nama Lengkap, NIS, NISN, Jenis Kelamin,
     Tanggal Lahir, Status (default Aktif), dan tautan akun (opsional).
  2. Pengguna mengisi field; validasi klien untuk wajib-isi dan format tanggal.
  3. Submit → kirim body ke server.
  4. Sukses → arahkan ke **Detail Siswa** yang baru dibuat; tampilkan toast
     "Siswa berhasil ditambahkan".
- **States:**
  - **loading:** tombol submit disabled + spinner saat request.
  - **error validasi (400):** tandai field dari `error.details[].field`
    (mis. Nama Lengkap wajib, format tanggal salah).
  - **error konflik (409):** tampilkan pesan pada field NIS/NISN
    ("NIS sudah dipakai di sekolah ini").
  - **error lain:** `403` (tidak berwenang), `404` (akun tautan tidak ada di
    sekolah), `401` (login ulang).
  - **success:** toast sukses + navigasi ke Detail.
- **API:** `POST /api/v1/students?schoolId=`

## 3. Detail Siswa

- **Role:** `admin_sekolah`, `super_admin`, `guru` (read-only).
- **Entry point:** klik baris pada Daftar Siswa atau setelah Tambah/Ubah sukses.
- **Steps:**
  1. Halaman memuat data siswa berdasarkan `id` (dan `schoolId` konteks untuk
     validasi silang).
  2. Menampilkan: Nama Lengkap, NIS, NISN, Jenis Kelamin, Tanggal Lahir,
     Status, tautan akun (bila ada), waktu dibuat/diubah.
  3. Admin melihat aksi **Ubah** dan **Nonaktifkan**; guru tidak.
- **States:**
  - **loading:** indikator muat.
  - **error 404:** "Siswa tidak ditemukan" (termasuk bila `schoolId` tidak
    cocok — mencegah bocor data sekolah lain).
  - **error 403/401:** pesan akses / login ulang.
  - **success:** detail tampil.
- **API:** `GET /api/v1/students?id=&schoolId=`

## 4. Ubah Siswa

- **Role:** `admin_sekolah`, `super_admin`.
- **Entry point:** tombol **Ubah** di halaman Detail Siswa.
- **Steps:**
  1. Form terisi data saat ini.
  2. Pengguna mengubah satu atau beberapa field (Nama, NIS, NISN, Jenis
     Kelamin, Tanggal Lahir, Status, tautan akun).
  3. Submit → kirim hanya field yang berubah (PATCH).
  4. Sukses → kembali ke Detail dengan data terbaru + toast "Perubahan
     tersimpan".
- **States:**
  - **loading:** tombol submit disabled + spinner.
  - **error validasi (400):** tandai field terkait; termasuk bila tidak ada
    field yang diubah.
  - **error konflik (409):** NIS/NISN bentrok dengan siswa aktif lain.
  - **error 404:** siswa hilang / `schoolId` tidak cocok.
  - **error 403/401:** akses / login ulang.
  - **success:** toast + navigasi Detail.
- **API:** `PATCH /api/v1/students?id=&schoolId=`

## 5. Nonaktifkan Siswa

- **Role:** `admin_sekolah`, `super_admin`.
- **Entry point:** tombol **Nonaktifkan** di halaman Detail Siswa.
- **Steps:**
  1. Klik Nonaktifkan → muncul dialog konfirmasi: "Nonaktifkan siswa ini?
     Data akan ditandai nonaktif dan tidak muncul sebagai data aktif, tetapi
     jejaknya tetap tersimpan."
  2. Pengguna memilih **Ya, Nonaktifkan** atau **Batal**.
  3. Ya → kirim permintaan nonaktifkan.
  4. Sukses → kembali ke Daftar (filter status tetap) + toast
     "Siswa dinonaktifkan".
- **States:**
  - **loading:** tombol konfirmasi disabled + spinner.
  - **error 404:** "Siswa tidak ditemukan".
  - **error 403/401:** akses / login ulang.
  - **success:** toast + navigasi Daftar; siswa hilang dari daftar aktif.
- **API:** `DELETE /api/v1/students?id=&schoolId=`

## 6. Penjagaan Akses & Isolasi Tenant (lintas alur)

- **Role:** semua peran.
- **Entry point:** semua halaman modul Master Siswa.
- **Steps:**
  1. Halaman hanya menampilkan data untuk sekolah tempat pengguna menjadi
     anggota; `schoolId` diambil dari konteks, bukan input bebas pengguna.
  2. Tombol tulis (Tambah/Ubah/Nonaktifkan) hanya dirender untuk
     `admin_sekolah`/`super_admin`.
  3. Bila server mengembalikan `403`, tampilkan status tanpa akses.
  4. Bila `schoolId` tidak cocok dengan resource, server mengembalikan `404`;
     UI menampilkan "tidak ditemukan" (bukan "terlarang") agar tidak
     membocorkan keberadaan data sekolah lain.
- **States:** loading / error 403 / error 404 / success.
- **API:** berlaku untuk seluruh endpoint `students` di atas.

## Ringkasan Pemakaian Endpoint

| Alur | Endpoint |
|---|---|
| 1. Daftar/Pencarian/Filter/Pagination | `GET /api/v1/students?schoolId=` |
| 2. Tambah | `POST /api/v1/students?schoolId=` |
| 3. Detail | `GET /api/v1/students?id=&schoolId=` |
| 4. Ubah | `PATCH /api/v1/students?id=&schoolId=` |
| 5. Nonaktifkan | `DELETE /api/v1/students?id=&schoolId=` |
| 6. Penjagaan akses/tenant | semua endpoint di atas |

## Catatan Open (belum memengaruhi alur)

- Field final form masih **Open** (Q-MN2-1) — form memakai field minimum
  proposal.
- Kewajiban NIS/NISN **Open** (Q-MN2-2); saat ini opsional.
- Kelas/rombel **Open** (Q-MN2-3) — belum ada di form/detail.
- Relasi wali **Open** (Q-MN2-4) — belum ada tampilan wali.
- Impor massal & foto/dokumen **Open** (Q-MN2-5) — belum ada alur.
- Hard vs soft delete **Open** (Q-MN2-6) — alur nonaktifkan sesuai usulan.
- Siapa boleh lihat/ubah **Open** (Q-MN2-7) — proposal admin tulis, guru baca.
