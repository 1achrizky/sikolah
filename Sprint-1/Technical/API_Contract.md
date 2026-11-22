# API Contract — Sprint 1: Fondasi Platform Multi-School

> **Status:** Proposal — belum disetujui. Endpoint, field, dan aturan di bawah adalah usulan teknis untuk memungkinkan pembahasan frontend/backend. Jangan dianggap sebagai kontrak final.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Format data:** JSON
> **Autentikasi proposal:** Bearer token. Mekanisme final masih **Open**.

## Ringkasan Endpoint Sprint 1

| No | Kelompok | Method | Endpoint | Fungsi | Akses |
|---|---|---|---|---|---|
| 1 | Auth | `POST` | `/api/v1/auth/login` | Login pengguna | Public |
| 2 | Auth | `POST` | `/api/v1/auth/logout` | Logout dan akhiri sesi | Auth |
| 3 | Auth | `GET` | `/api/v1/auth/me` | Ambil identitas sesi aktif | Auth |
| 4 | Modul | `GET` | `/api/v1/modules` | Lihat katalog modul | Super Admin |
| 5 | Sekolah | `GET` | `/api/v1/schools` | Daftar sekolah | Super Admin |
| 6 | Sekolah | `POST` | `/api/v1/schools` | Buat sekolah | Super Admin |
| 7 | Sekolah | `GET` | `/api/v1/schools?id={schoolId}` | Detail sekolah | Super Admin / anggota sekolah |
| 8 | Sekolah | `PATCH` | `/api/v1/schools?id={schoolId}` | Ubah profil sekolah | Super Admin / Admin Sekolah |
| 9 | Modul | `GET` | `/api/v1/school-modules?schoolId={schoolId}` | Lihat modul aktif sekolah | Super Admin / anggota sekolah |
| 10 | Modul | `PUT` | `/api/v1/school-modules?schoolId={schoolId}` | Ubah modul aktif sekolah | Super Admin |
| 11 | Pengguna | `GET` | `/api/v1/users?schoolId={schoolId}` | Daftar pengguna sekolah | Super Admin / Admin Sekolah |
| 12 | Pengguna | `POST` | `/api/v1/users?schoolId={schoolId}` | Tambah pengguna sekolah | Super Admin / Admin Sekolah |
| 13 | Pengguna | `PATCH` | `/api/v1/users?id={userId}` | Ubah data/peran pengguna | Super Admin / Admin Sekolah |
| 14 | Pengguna | `DELETE` | `/api/v1/users?id={userId}` | Nonaktifkan pengguna | Super Admin / Admin Sekolah |

**Catatan:**
- Seluruh endpoint pada tabel di atas masih berstatus **Proposal** dan belum boleh dianggap sebagai kontrak final.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 1.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

### URL dan Query Parameter

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list dan create.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/nonaktifkan, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna pada sekolah tersebut. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404` agar tidak membocorkan keberadaan data.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Endpoint aksi seperti `login`, `logout`, dan `me` memakai segmen path statis, bukan identifier dinamis.
- Katalog modul global memakai `/api/v1/modules`; konfigurasi modul per sekolah memakai `/api/v1/school-modules?schoolId=...` agar tidak ambigu.

### Autentikasi dan Otorisasi

- Endpoint bertanda **Public** tidak memerlukan autentikasi.
- Endpoint bertanda **Auth** memerlukan sesi valid.
- Endpoint bertanda **Super Admin** hanya untuk peran Super Admin.
- Endpoint sekolah wajib memeriksa keanggotaan pengguna pada `schoolId`. Penolakan dilakukan di server.
- Modul yang tidak aktif untuk sekolah harus ditolak oleh backend.

### Format Error Proposal

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [
      { "field": "name", "message": "Nama wajib diisi" }
    ]
  }
}
```

Kode status yang digunakan: `400` validasi, `401` belum terautentikasi, `403` tidak berwenang, `404` tidak ditemukan, `409` konflik data.

### Format List Proposal

```json
{
  "data": [],
  "meta": { "page": 1, "per_page": 20, "total": 0 }
}
```

### Peran Proposal

`super_admin`, `admin_sekolah`, `guru`, `siswa`, `wali_siswa`.

---

## 1. Login

- **Method:** `POST`
- **Path:** `/api/v1/auth/login`
- **Auth:** Public
- **Request:**

```json
{
  "email": "admin@sekolah.example",
  "password": "<rahasia>"
}
```

- **Response `200`:**

```json
{
  "data": {
    "token": "<token>",
    "user": {
      "id": "<user-id>",
      "name": "Nama Pengguna",
      "email": "admin@sekolah.example",
      "isSuperAdmin": false,
      "memberships": [
        {
          "schoolId": "<school-id>",
          "schoolName": "SMA Contoh",
          "roles": ["admin_sekolah"]
        }
      ]
    }
  }
}
```

- **Validasi:** email wajib dan berformat valid; password wajib.
- **Error:** `401` kredensial salah; `403` akun tidak aktif.
- **Aturan:** respons tidak boleh mengirim password atau hash.
- **Open:** identifier selain email, mekanisme token, MFA, dan masa berlaku sesi.

## 2. Logout

- **Method:** `POST`
- **Path:** `/api/v1/auth/logout`
- **Auth:** Auth
- **Response:** `204 No Content`
- **Aturan:** token/sesi aktif harus tidak dapat digunakan kembali.
- **Open:** apakah logout berlaku untuk semua perangkat.

## 3. Current User

- **Method:** `GET`
- **Path:** `/api/v1/auth/me`
- **Auth:** Auth
- **Response `200`:** objek `user` yang sama dengan respons login, tanpa token.
- **Error:** `401` sesi tidak valid.

## 4. Katalog Modul

- **Method:** `GET`
- **Path:** `/api/v1/modules`
- **Auth:** Super Admin
- **Response `200`:**

```json
{
  "data": [
    {
      "code": "absensi",
      "name": "Absensi",
      "description": "Mengelola dan memantau kehadiran siswa.",
      "isActive": true
    }
  ]
}
```

- **Aturan:** kode modul mengikuti daftar README. Penambahan modul baru memerlukan keputusan produk.
- **Open:** apakah katalog dapat diubah melalui UI atau hanya melalui seed/konfigurasi.

## 5. Daftar Sekolah

- **Method:** `GET`
- **Path:** `/api/v1/schools`
- **Auth:** Super Admin
- **Query proposal:** `page`, `per_page`, `search`, `status`
- **Response `200`:** list sekolah dengan `id`, `name`, `slug`, `status`, `createdAt`.
- **Open:** filter dan urutan final.

## 6. Buat Sekolah

- **Method:** `POST`
- **Path:** `/api/v1/schools`
- **Auth:** Super Admin
- **Request:**

```json
{
  "name": "SMA Contoh",
  "slug": "sma-contoh",
  "status": "active"
}
```

- **Response `201`:** objek sekolah yang dibuat. Header `Location: /api/v1/schools?id=<school-id>`.
- **Validasi:** `name` wajib; `slug` unik dan berformat URL-friendly; `status` bernilai `active` atau `inactive`.
- **Error:** `400` validasi; `409` slug sudah dipakai.
- **Open:** field profil sekolah lain (alamat, kontak, logo, zona waktu) belum ditentukan.

## 7. Detail dan Ubah Sekolah

### 7.1 Detail Sekolah

- **Method:** `GET`
- **Path:** `/api/v1/schools`
- **Query wajib:** `id` (ID sekolah)
- **Auth:** Auth; Super Admin atau anggota sekolah.
- **Response `200`:** data sekolah.
- **Error:** `400` id tidak valid; `404` sekolah tidak ditemukan; `403` bukan anggota.

### 7.2 Ubah Sekolah

- **Method:** `PATCH`
- **Path:** `/api/v1/schools`
- **Query wajib:** `id` (ID sekolah)
- **Auth:** Super Admin; Admin Sekolah dengan batasan field.
- **Request proposal:** field yang boleh diubah: `name`, `slug`, `status`.
- **Aturan:** Admin Sekolah tidak boleh mengubah `status` kecuali diputuskan lain. **Open.**
- **Error:** `400`, `403`, `404`, `409`.

## 8. Modul Sekolah

### 8.1 Lihat Modul Sekolah

- **Method:** `GET`
- **Path:** `/api/v1/school-modules`
- **Query wajib:** `schoolId`
- **Auth:** Auth; anggota sekolah atau Super Admin.
- **Response `200`:**

```json
{
  "data": [
    { "code": "absensi", "name": "Absensi", "enabled": true }
  ]
}
```

### 8.2 Ubah Modul Sekolah

- **Method:** `PUT`
- **Path:** `/api/v1/school-modules`
- **Query wajib:** `schoolId`
- **Auth:** Super Admin
- **Request:**

```json
{
  "modules": [
    { "code": "absensi", "enabled": true },
    { "code": "cbt", "enabled": false }
  ]
}
```

- **Aturan:** kode modul harus ada di katalog; perubahan harus tercatat waktunya.
- **Error:** `400` kode tidak dikenal; `403`; `404`.
- **Open:** apakah perubahan modul langsung berlaku atau memerlukan konfirmasi.

## 9. Pengguna Sekolah

### 9.1 Daftar Pengguna

- **Method:** `GET`
- **Path:** `/api/v1/users`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `search`, `role`, `status`
- **Auth:** Super Admin atau Admin Sekolah pada sekolah tersebut.
- **Response `200`:** list pengguna dengan `id`, `name`, `email`, `roles`, `status`.

### 9.2 Tambah Pengguna

- **Method:** `POST`
- **Path:** `/api/v1/users`
- **Query wajib:** `schoolId`
- **Auth:** Super Admin atau Admin Sekolah.
- **Request:**

```json
{
  "name": "Nama Pengguna",
  "email": "guru@sekolah.example",
  "roles": ["guru"],
  "status": "active"
}
```

- **Response `201`:** objek pengguna. Header `Location: /api/v1/users?id=<user-id>`.
- **Validasi:** `name` wajib; `email` wajib dan unik; `roles` minimal satu dan hanya peran yang diizinkan; Admin Sekolah tidak boleh menetapkan `super_admin`.
- **Error:** `400`, `403`, `409` email sudah dipakai.
- **Open:** cara pembuatan password/undangan akun; apakah email unik global atau per sekolah.

### 9.3 Ubah Pengguna

- **Method:** `PATCH`
- **Path:** `/api/v1/users`
- **Query wajib:** `id` (ID pengguna)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Super Admin atau Admin Sekolah.
- **Request proposal:** `name`, `email`, `roles`, `status`.
- **Aturan:** perubahan peran harus divalidasi; Admin Sekolah tidak boleh menaikkan peran menjadi `super_admin`; pengguna hanya boleh diubah jika menjadi anggota sekolah tersebut.
- **Error:** `400`, `403`, `404`, `409`.

### 9.4 Hapus/Nonaktifkan Pengguna

- **Method:** `DELETE`
- **Path:** `/api/v1/users`
- **Query wajib:** `id` (ID pengguna)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Super Admin atau Admin Sekolah.
- **Response:** `204`.
- **Aturan proposal:** gunakan nonaktifkan (soft delete) agar jejak data modul tidak rusak. Admin terakhir tidak boleh dinonaktifkan.
- **Open:** hard delete vs nonaktifkan; aturan admin terakhir.

## 10. Relasi Data Proposal

```text
School 1 --- N Membership N --- 1 User
School 1 --- N SchoolModule N --- 1 Module
Membership --- N Role
```

- `Membership` menghubungkan pengguna dengan sekolah dan peran.
- Super Admin tidak memerlukan membership sekolah.
- Modul aktif ditentukan per sekolah.

## Pertanyaan Terbuka

1. Apakah autentikasi memakai token, session, atau lainnya?
2. Apakah satu pengguna boleh memiliki banyak membership sekolah?
3. Apakah peran dapat dikustomisasi?
4. Apakah Super Admin dapat mengakses endpoint data operasional sekolah?
5. Bagaimana aturan password, undangan akun, dan reset password?
6. Apakah `slug` sekolah diperlukan untuk pendaftaran publik pada Sprint 4?
7. Apakah modul yang tidak aktif harus mengembalikan `403` atau `404`?
