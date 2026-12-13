# API Contract — Sprint 1 (MN1 Platform Foundation)

> **Sprint:** `MN1-Platform-Foundation/Sprints/Sprint_1`
> **Sumber kebenaran:** implementasi backend Rust/Axum di `backend/`
> (`src/router.rs`, modul `auth`, `catalog`, `school`, `school_module`, `user`,
> `shared/response.rs`, `shared/error.rs`, `migrations/0001_init.sql`).
> **Sifat:** dokumentasi endpoint yang **sudah diimplementasikan**, bukan usulan
> fitur baru — kecuali bagian bertanda `[Target]` yang berasal dari keputusan
> 2026-12-13 dan **belum diimplementasikan**.
> **Base path:** `/api/v1`
>
> **Revisi 2026-12-13 `[Target]`:** login email + password, satu akun satu
> sekolah, email boleh sama dengan password berbeda, kebijakan password, undangan
> aktivasi akun lewat email, lupa password lewat email, dan endpoint audit log.
> Backend berjalan masih memakai email unik global + multi-membership serta belum
> memiliki audit log, alur undangan/aktivasi, ganti password, dan reset password.

## 1. Konvensi Umum

### 1.1 Identifier

Identifier dikirim melalui **query parameter**, bukan path parameter:

- `?id=<uuid>` untuk resource tunggal (sekolah, pengguna).
- `?schoolId=<uuid>` untuk konteks/tenant sekolah.
- Pada endpoint yang menerima keduanya, `schoolId` berfungsi sebagai pengaman
  tenant dan harus sama dengan `id`; jika berbeda → `404`.

### 1.2 Envelope Sukses

Objek tunggal:

```json
{ "data": { } }
```

Daftar:

```json
{
  "data": [],
  "meta": { "page": 1, "per_page": 20, "total": 0 }
}
```

Operasi tanpa isi (`logout`, `DELETE /users`) mengembalikan `204 No Content`
tanpa body.

### 1.3 Envelope Error

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [
      { "field": "email", "message": "format email tidak valid" }
    ]
  }
}
```

- `details` hanya muncul untuk error validasi; properti dihilangkan bila kosong.
- Kode status dan `code`:

| HTTP | `code` | Kapan |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Field/query tidak valid |
| 400 | `INVALID_TOKEN` | Token undangan/reset tidak valid, kedaluwarsa, atau sudah dipakai |
| 401 | `UNAUTHORIZED` | Token tidak ada/tidak valid/kedaluwarsa, atau kredensial salah |
| 403 | `FORBIDDEN` | Terautentikasi tetapi tidak berwenang, atau akun nonaktif |
| 404 | `NOT_FOUND` | Resource tidak ditemukan / bukan anggota |
| 409 | `CONFLICT` | Slug/email bentrok, admin terakhir |
| 409 | `PASSWORD_REUSED` | Password baru sama dengan akun lain beremail sama |
| 429 | `RATE_LIMITED` | Permintaan undangan/reset terlalu sering |
| 500 | `INTERNAL_ERROR` | Kesalahan server |

### 1.4 Autentikasi

- `[Target]` Login: `email` + `password`. Tidak ada kode sekolah.
- `[Target]` Email boleh sama di sekolah berbeda; password setiap akun dengan
  email tersebut wajib berbeda, sehingga pasangan email + password menentukan
  akun.
- `[Target]` Akun baru dibuat berstatus `invited` tanpa password. Pemilik
  menerima email berisi tautan sekali pakai untuk menetapkan password sendiri
  melalui `POST /auth/accept-invitation`; tidak ada password sementara.
- `[Target]` Kebijakan password: minimal 10 karakter, mengandung huruf besar,
  huruf kecil, angka, dan karakter khusus.
- `[Target]` Lupa password: `POST /auth/forgot-password` mengirim tautan reset
  per akun; `POST /auth/reset-password` menetapkan password baru dengan token
  sekali pakai.
- Server mengembalikan bearer token **opaque** (base64 URL-safe).
- Klien mengirim `Authorization: Bearer <token>`.
- DB hanya menyimpan hash SHA-256 token; logout menghapus sesi sehingga token
  langsung tidak berlaku.
- Masa berlaku token dari `TOKEN_TTL_HOURS` (default 24 jam).
- Sesi hanya valid bila pengguna `status = active` dan `deleted_at IS NULL`.

### 1.5 Format Data

- JSON memakai `camelCase`; kolom DB `snake_case`.
- Tanggal/waktu: ISO-8601 UTC (`createdAt`, dll).
- `roles` adalah array kode peran: `super_admin`, `admin_sekolah`, `guru`,
  `staf`, `siswa`, `wali_siswa`.
- Paginasi: `page` default `1` (min 1), `per_page` default `20` (rentang 1–100).
- Query yang tidak dikenal pada endpoint → `400 VALIDATION_ERROR`.

## 2. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | POST | `/api/v1/auth/login` | CREATE | Public |
| 2 | POST | `/api/v1/auth/logout` | CREATE | Terautentikasi |
| 3 | GET | `/api/v1/auth/me` | CREATE | Terautentikasi |
| 4 | GET | `/api/v1/modules` | CREATE | `super_admin` |
| 5 | GET | `/api/v1/schools` | CREATE | `super_admin` |
| 6 | GET | `/api/v1/schools?id=` | CREATE | Anggota sekolah, `super_admin` |
| 7 | POST | `/api/v1/schools` | CREATE | `super_admin` |
| 8 | PATCH | `/api/v1/schools?id=` | CREATE | `super_admin`; `admin_sekolah` (tanpa `status`) |
| 9 | GET | `/api/v1/school-modules?schoolId=` | CREATE | Anggota sekolah, `super_admin` |
| 10 | PUT | `/api/v1/school-modules?schoolId=` | CREATE | `super_admin` |
| 11 | GET | `/api/v1/users?schoolId=` | CREATE | `super_admin`, `admin_sekolah` |
| 12 | POST | `/api/v1/users?schoolId=` | CREATE | `super_admin`, `admin_sekolah` |
| 13 | PATCH | `/api/v1/users?id=` | CREATE | `super_admin`, `admin_sekolah` |
| 14 | DELETE | `/api/v1/users?id=` | CREATE | `super_admin`, `admin_sekolah` |
| 15 | GET | `/api/v1/audit-logs?schoolId=` | CREATE | `super_admin`, `admin_sekolah` `[Target]` |
| 16 | POST | `/api/v1/auth/change-password` | CREATE | Terautentikasi `[Target]` |
| 17 | POST | `/api/v1/auth/forgot-password` | CREATE | Public `[Target]` |
| 18 | POST | `/api/v1/auth/reset-password` | CREATE | Public (token) `[Target]` |
| 19 | POST | `/api/v1/auth/accept-invitation` | CREATE | Public (token) `[Target]` |
| 20 | POST | `/api/v1/user-invitations?schoolId=` | CREATE | `super_admin`, `admin_sekolah` `[Target]` |

Semua endpoint berstatus `CREATE` karena merupakan endpoint baru pada Sprint 1;
tidak ada endpoint `CHANGE`.

Catatan peran:
- `[Target]` `admin_sekolah` terikat pada satu sekolah; akunnya tidak dapat
  menjadi anggota sekolah lain.
- `super_admin` adalah akun platform tanpa sekolah dan boleh mengakses penuh
  data operasional sekolah. Setiap baca lintas sekolah dicatat di audit log.

---

## 3. Detail Endpoint

## POST /api/v1/auth/login

- **Notes:** `[Target]` Autentikasi email + password; membuat sesi dan
  mengembalikan token beserta identitas pengguna dan satu keanggotaan. Server
  hanya mempertimbangkan akun `status = active`, `deleted_at IS NULL`, dan
  `password_hash IS NOT NULL` (akun `invited` belum punya password). Untuk
  setiap kandidat dengan email tersebut, server memverifikasi password
  (Argon2id). Karena password antar-akun beremail sama wajib berbeda, tepat
  satu akun harus cocok. Jika tidak ada yang cocok → `401`; jika lebih dari satu
  cocok (anomali data) → `401` dan catat audit.
- **Authorization:** Public.
- **Headers:** `Content-Type: application/json`.

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| email | yes | string | Format email valid, maks 254, dicocokkan lowercase. Boleh sama di beberapa sekolah |
| password | yes | string | Tidak boleh kosong |

### Request Body

```json
{
  "email": "admin@sekolah.id",
  "password": "rahasia"
}
```

### Responses

**200 OK**

```json
{
  "data": {
    "token": "opaque-token",
    "user": {
      "id": "uuid",
      "name": "Nama Pengguna",
      "email": "admin@sekolah.id",
      "isSuperAdmin": false,
      "memberships": [
        {
          "schoolId": "uuid",
          "schoolName": "SMA Contoh",
          "roles": ["admin_sekolah"]
        }
      ]
    }
  }
}
```

**400 Bad Request** — email/password tidak valid.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [{ "field": "password", "message": "wajib diisi" }]
  }
}
```

**401 Unauthorized** — email atau password salah, atau akun masih `invited`.
Pesan tidak membocorkan bagian mana yang salah atau apakah email terdaftar.

```json
{ "error": { "code": "UNAUTHORIZED", "message": "Autentikasi diperlukan" } }
```

**403 Forbidden** — kredensial benar tetapi akun nonaktif.

```json
{ "error": { "code": "FORBIDDEN", "message": "Akun tidak aktif" } }
```

## POST /api/v1/auth/logout

- **Notes:** Menghapus sesi aktif berdasarkan token yang dikirim. Token langsung
  tidak berlaku.
- **Authorization:** Terautentikasi (bearer token).
- **Headers:** `Authorization: Bearer <token>`.
- **Query:** tidak ada.

### Request Body

Tidak ada.

### Responses

**204 No Content** — sesi dihapus, tanpa body.

**401 Unauthorized** — token tidak ada/tidak valid.

```json
{ "error": { "code": "UNAUTHORIZED", "message": "Autentikasi diperlukan" } }
```

## POST /api/v1/auth/change-password `[Target]`

- **Notes:** Mengganti password pengguna yang sedang login. Password baru tidak
  boleh sama dengan password saat ini dan tidak boleh sama dengan password akun
  lain yang memakai email sama (case-insensitive). Pengecekan dilakukan server
  dengan memverifikasi password kandidat terhadap hash akun lain tersebut.
  Setelah berhasil, `password_changed_at` diisi dan sesi lain dicabut.
- **Authorization:** Terautentikasi (bearer token).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| currentPassword | yes | string | Password saat ini; salah → `401` |
| newPassword | yes | string | `[Target]` Minimal 10 karakter, huruf besar, huruf kecil, angka, karakter khusus; berbeda dari password saat ini dan password akun lain beremail sama |

### Request Body

```json
{ "currentPassword": "rahasia-lama", "newPassword": "rahasia-baru" }
```

### Responses

**204 No Content** — password diperbarui, tanpa body.

**400 Bad Request** — field tidak valid.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "newPassword", "message": "wajib diisi" }] } }
```

**401 Unauthorized** — password saat ini salah atau sesi tidak valid.

```json
{ "error": { "code": "UNAUTHORIZED", "message": "Password saat ini salah" } }
```

**409 Conflict** — password baru sudah dipakai akun lain dengan email sama.

```json
{ "error": { "code": "PASSWORD_REUSED", "message": "Password sudah dipakai akun lain dengan email ini" } }
```

## POST /api/v1/auth/forgot-password `[Target]`

- **Notes:** Meminta tautan reset password. Server selalu membalas `202` dengan
  pesan umum, baik email terdaftar maupun tidak, untuk mencegah enumerasi akun.
  Jika ada akun aktif dengan email tersebut, server membuat token reset untuk
  **setiap akun** dan mengirim satu email per akun (berisi nama sekolah dan
  tautan khusus akun itu). Token disimpan sebagai hash, berbatas waktu, dan
  sekali pakai.
- **Authorization:** Public.
- **Headers:** `Content-Type: application/json`.
- **Rate limit:** usulan per email dan per IP; respons `429` bila terlampaui.

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| email | yes | string | Format email valid, maks 254, dicocokkan lowercase |

### Request Body

```json
{ "email": "admin@sekolah.id" }
```

### Responses

**202 Accepted** — selalu pesan umum, tanpa informasi keberadaan akun.

```json
{ "data": { "message": "Jika email terdaftar, tautan reset sudah dikirim." } }
```

**400 Bad Request** — format email tidak valid.

**429 Too Many Requests** — permintaan terlalu sering.

## POST /api/v1/auth/reset-password `[Target]`

- **Notes:** Menetapkan password baru memakai token dari email. Server
  memvalidasi token (ada, belum kedaluwarsa, belum dipakai), menerapkan
  kebijakan password dan aturan "password tidak boleh sama dengan akun lain
  beremail sama", lalu memperbarui password, mengisi `password_changed_at`,
  menghapus token lain akun tersebut, dan mencabut semua sesi. Token tidak
  memberi sesi login.
- **Authorization:** Public (memegang token).
- **Headers:** `Content-Type: application/json`.

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| token | yes | string | Token mentah dari tautan email |
| newPassword | yes | string | Minimal 10 karakter, huruf besar, huruf kecil, angka, karakter khusus; berbeda dari akun lain beremail sama |

### Request Body

```json
{ "token": "token-dari-email", "newPassword": "rahasia-baru" }
```

### Responses

**204 No Content** — password diperbarui, tanpa body.

**400 INVALID_TOKEN** — token salah, kedaluwarsa, atau sudah dipakai.

```json
{ "error": { "code": "INVALID_TOKEN", "message": "Tautan reset tidak valid atau sudah kedaluwarsa" } }
```

**400 Bad Request** — password tidak memenuhi kebijakan.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "newPassword", "message": "minimal 10 karakter" }] } }
```

**409 Conflict** — password sudah dipakai akun lain dengan email sama.

```json
{ "error": { "code": "PASSWORD_REUSED", "message": "Password sudah dipakai akun lain dengan email ini" } }
```

## POST /api/v1/auth/accept-invitation `[Target]`

- **Notes:** Mengaktifkan akun `invited` dan menetapkan password dari tautan
  email undangan. Server memvalidasi token (ada, belum kedaluwarsa, belum
  dipakai, akun masih `invited`), menerapkan kebijakan password dan aturan
  "password tidak boleh sama dengan akun lain beremail sama", lalu menyimpan
  hash, mengisi `password_changed_at`, mengubah status akun menjadi `active`,
  menandai token terpakai, dan menghapus token undangan lain milik akun
  tersebut. Token tidak memberi sesi login.
- **Authorization:** Public (memegang token).
- **Headers:** `Content-Type: application/json`.

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| token | yes | string | Token mentah dari tautan email undangan |
| newPassword | yes | string | Minimal 10 karakter, huruf besar, huruf kecil, angka, karakter khusus; berbeda dari akun lain beremail sama |

### Request Body

```json
{ "token": "token-dari-email", "newPassword": "rahasia-baru" }
```

### Responses

**204 No Content** — akun aktif, tanpa body.

**400 INVALID_TOKEN** — token salah, kedaluwarsa, sudah dipakai, atau akun
sudah aktif.

```json
{ "error": { "code": "INVALID_TOKEN", "message": "Tautan undangan tidak valid atau sudah kedaluwarsa" } }
```

**400 Bad Request** — password tidak memenuhi kebijakan.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "newPassword", "message": "minimal 10 karakter" }] } }
```

**409 Conflict** — password sudah dipakai akun lain dengan email sama.

```json
{ "error": { "code": "PASSWORD_REUSED", "message": "Password sudah dipakai akun lain dengan email ini" } }
```

## GET /api/v1/auth/me

- **Notes:** `[Target]` Mengembalikan identitas pengguna dari sesi aktif
  beserta satu sekolah dan perannya. `memberships` berisi 0 atau 1 elemen:
  kosong untuk Super Admin, satu untuk pengguna sekolah.
- **Authorization:** Terautentikasi.
- **Headers:** `Authorization: Bearer <token>`.
- **Query:** tidak ada (query apa pun ditolak `400`).

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "name": "Nama Pengguna",
    "email": "admin@sekolah.id",
    "isSuperAdmin": false,
    "memberships": [
      { "schoolId": "uuid", "schoolName": "SMA Contoh", "roles": ["admin_sekolah"] }
    ]
  }
}
```

**401 Unauthorized**

```json
{ "error": { "code": "UNAUTHORIZED", "message": "Autentikasi diperlukan" } }
```

## GET /api/v1/modules

- **Notes:** Menampilkan seluruh katalog modul aktif (termasuk `isActive`).
  Katalog di-seed dari README dan belum dapat diubah lewat API.
- **Authorization:** `super_admin` saja.
- **Headers:** `Authorization: Bearer <token>`.
- **Query:** tidak ada.

### Response Item

| Field | Type | Notes |
|---|---|---|
| code | string | Kode modul, mis. `absensi` |
| name | string | Nama modul |
| description | string | Deskripsi |
| isActive | boolean | Status aktif katalog |

### Responses

**200 OK**

```json
{
  "data": [
    { "code": "absensi", "name": "Absensi", "description": "Kehadiran siswa", "isActive": true },
    { "code": "spp", "name": "SPP", "description": "Tagihan dan pembayaran", "isActive": true }
  ]
}
```

**403 Forbidden** — bukan Super Admin.

```json
{ "error": { "code": "FORBIDDEN", "message": "katalog modul hanya untuk Super Admin" } }
```

## GET /api/v1/schools

- **Notes:** Daftar sekolah dengan paginasi, pencarian nama, dan filter status.
  `status` yang tidak dikenal tidak menghasilkan error, melainkan daftar kosong
  (filter exact).
- **Authorization:** `super_admin` saja.
- **Headers:** `Authorization: Bearer <token>`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| page | no | integer | Default 1, min 1 |
| per_page | no | integer | Default 20, 1–100 |
| search | no | string | Cari pada `name` (ILIKE), maks 100 |
| status | no | string | `active` / `inactive` (filter exact) |

### Response Item

| Field | Type | Notes |
|---|---|---|
| id | uuid | |
| name | string | |
| slug | string | |
| status | string | `active` / `inactive` |
| createdAt | datetime | ISO-8601 |

### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "SMA Contoh",
      "slug": "sma-contoh",
      "status": "active",
      "createdAt": "2026-01-01T00:00:00Z"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

**400 Bad Request** — `search` > 100 karakter, paginasi tidak valid.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "search", "message": "maksimum 100 karakter" }] } }
```

**403 Forbidden** — bukan Super Admin.

```json
{ "error": { "code": "FORBIDDEN", "message": "daftar sekolah hanya untuk Super Admin" } }
```

## GET /api/v1/schools?id=

- **Notes:** Detail satu sekolah. Bila `schoolId` dikirim, nilainya harus sama
  dengan `id` (pengaman tenant); jika berbeda → `404`.
- **Authorization:** Anggota sekolah tersebut atau `super_admin`.
- **Headers:** `Authorization: Bearer <token>`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID sekolah |
| schoolId | no | uuid | Harus sama dengan `id`; jika tidak → 404 |

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "name": "SMA Contoh",
    "slug": "sma-contoh",
    "status": "active",
    "createdAt": "2026-01-01T00:00:00Z"
  }
}
```

**400 Bad Request** — `id`/`schoolId` bukan UUID atau query tidak dikenal.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "id", "message": "format id tidak valid" }] } }
```

**403 Forbidden** — bukan anggota sekolah.

```json
{ "error": { "code": "FORBIDDEN", "message": "bukan anggota sekolah" } }
```

**404 Not Found** — sekolah tidak ada atau `schoolId` ≠ `id`.

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

## POST /api/v1/schools

- **Notes:** Membuat sekolah baru. `slug` divalidasi URL-friendly dan unik.
  Respons menyertakan header `Location: /api/v1/schools?id=<id>`.
- **Authorization:** `super_admin`.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.
- **Query:** tidak ada.

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| name | yes | string | 1–100 karakter setelah trim |
| slug | yes | string | Maks 100; dinormalisasi lowercase; huruf kecil, angka, `-`; tidak diawali/diakhiri `-` |
| status | no | string | Default `active`; `active`/`inactive` |

### Request Body

```json
{ "name": "SMA Contoh", "slug": "sma-contoh", "status": "active" }
```

### Responses

**201 Created** — header `Location: /api/v1/schools?id=<id>`.

```json
{
  "data": {
    "id": "uuid",
    "name": "SMA Contoh",
    "slug": "sma-contoh",
    "status": "active",
    "createdAt": "2026-01-01T00:00:00Z"
  }
}
```

**400 Bad Request** — validasi nama/slug/status.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "slug", "message": "harus URL-friendly: huruf kecil, angka, dan tanda hubung" }] } }
```

**403 Forbidden** — bukan Super Admin.

```json
{ "error": { "code": "FORBIDDEN", "message": "membuat sekolah hanya untuk Super Admin" } }
```

**409 Conflict** — slug sudah dipakai.

```json
{ "error": { "code": "CONFLICT", "message": "slug sudah dipakai" } }
```

## PATCH /api/v1/schools?id=

- **Notes:** Mengubah sebagian data sekolah. Minimal satu field harus diisi.
  `admin_sekolah` boleh mengubah `name`/`slug`, tetapi **tidak** `status`
  (`403`). Status sekolah hanya dapat diubah Super Admin karena menentukan
  akses layanan sekolah terhadap pemilik aplikasi. Bila `schoolId` dikirim,
  harus sama dengan `id`.
- **Authorization:** `super_admin`, atau `admin_sekolah` pada sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID sekolah |
| schoolId | no | uuid | Harus sama dengan `id` |

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| name | no | string | 1–100 karakter bila dikirim |
| slug | no | string | Aturan slug; unik |
| status | no | string | `active`/`inactive`; hanya Super Admin |

### Request Body

```json
{ "name": "SMA Contoh Baru", "slug": "sma-contoh-baru" }
```

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "name": "SMA Contoh Baru",
    "slug": "sma-contoh-baru",
    "status": "active",
    "createdAt": "2026-01-01T00:00:00Z"
  }
}
```

**400 Bad Request** — tidak ada field diubah, atau validasi gagal.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "body", "message": "tidak ada field yang diubah" }] } }
```

**403 Forbidden** — bukan admin sekolah, atau `admin_sekolah` mencoba mengubah
`status`.

```json
{ "error": { "code": "FORBIDDEN", "message": "Admin Sekolah tidak boleh mengubah status sekolah" } }
```

**404 Not Found** — sekolah tidak ada.

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

**409 Conflict** — slug sudah dipakai.

```json
{ "error": { "code": "CONFLICT", "message": "slug sudah dipakai" } }
```

## GET /api/v1/school-modules?schoolId=

- **Notes:** Menampilkan seluruh modul aktif di katalog beserta status
  aktivasi untuk sekolah (`enabled`). Modul tanpa baris `school_modules`
  dianggap `false`.
- **Authorization:** Anggota sekolah tersebut atau `super_admin`.
- **Headers:** `Authorization: Bearer <token>`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | ID sekolah |

### Response Item

| Field | Type | Notes |
|---|---|---|
| code | string | Kode modul |
| name | string | Nama modul |
| enabled | boolean | Aktif untuk sekolah ini |

### Responses

**200 OK**

```json
{
  "data": [
    { "code": "absensi", "name": "Absensi", "enabled": true },
    { "code": "spp", "name": "SPP", "enabled": false }
  ]
}
```

**400 Bad Request** — `schoolId` wajib/format salah.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "schoolId", "message": "wajib diisi" }] } }
```

**403 Forbidden** — bukan anggota sekolah.

```json
{ "error": { "code": "FORBIDDEN", "message": "bukan anggota sekolah" } }
```

**404 Not Found** — sekolah tidak ada.

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

## PUT /api/v1/school-modules?schoolId=

- **Notes:** Mengatur aktivasi modul sekolah secara batch dan atomik. Body
  memuat daftar toggle; kode modul harus ada di katalog aktif. Kode duplikat:
  nilai terakhir menang. Operasi berupa upsert, bukan menghapus baris.
  Respons berisi daftar modul terbaru.
- **Authorization:** `super_admin`.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | ID sekolah |

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| modules | yes | array | Minimal satu item |
| modules[].code | yes | string | Harus kode modul aktif di katalog |
| modules[].enabled | yes | boolean | Status aktivasi |

### Request Body

```json
{
  "modules": [
    { "code": "absensi", "enabled": true },
    { "code": "spp", "enabled": false }
  ]
}
```

### Responses

**200 OK**

```json
{
  "data": [
    { "code": "absensi", "name": "Absensi", "enabled": true },
    { "code": "spp", "name": "SPP", "enabled": false }
  ]
}
```

**400 Bad Request** — `modules` kosong, kode tidak dikenal, atau `schoolId`
tidak valid.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [{ "field": "modules", "message": "kode modul tidak_dikenal tidak dikenal" }]
  }
}
```

**403 Forbidden** — bukan Super Admin.

```json
{ "error": { "code": "FORBIDDEN", "message": "mengubah modul sekolah hanya untuk Super Admin" } }
```

**404 Not Found** — sekolah tidak ada.

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

## GET /api/v1/users?schoolId=

- **Notes:** Daftar pengguna yang menjadi anggota sekolah, dengan paginasi,
  pencarian nama/email, filter peran, dan filter status. Hanya pengguna yang
  belum di-soft-delete yang tampil, termasuk akun berstatus `invited`.
- **Authorization:** `super_admin` atau `admin_sekolah` pada sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | ID sekolah |
| page | no | integer | Default 1 |
| per_page | no | integer | Default 20, 1–100 |
| search | no | string | Nama/email (ILIKE), maks 100 |
| role | no | string | Salah satu dari enam peran (`super_admin`, `admin_sekolah`, `guru`, `staf`, `siswa`, `wali_siswa`) |
| status | no | string | `active` / `inactive` / `invited` |

### Response Item

| Field | Type | Notes |
|---|---|---|
| id | uuid | |
| name | string | |
| email | string | |
| roles | string[] | Peran pada sekolah ini |
| status | string | `active` / `inactive` / `invited` |

### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Budi",
      "email": "budi@sekolah.id",
      "roles": ["guru"],
      "status": "active"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

**400 Bad Request** — `schoolId` tidak ada, `role`/`status` tidak dikenal,
`search` terlalu panjang, paginasi salah.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "schoolId", "message": "wajib diisi" }] } }
```

**403 Forbidden** — bukan Super Admin/Admin Sekolah pada sekolah itu.

```json
{ "error": { "code": "FORBIDDEN", "message": "daftar pengguna hanya untuk Super Admin atau Admin Sekolah" } }
```

**404 Not Found** — sekolah tidak ada.

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

## POST /api/v1/users?schoolId=

- **Notes:** Membuat akun pengguna baru sekaligus keanggotaan di sekolah dan
  peran awalnya. `[Target]` Akun selalu dibuat berstatus `invited` tanpa
  password (`password_hash IS NULL`), lalu server membuat token undangan dan
  mengirim email berisi tautan untuk menetapkan password sendiri. Tidak ada
  password sementara yang dikembalikan atau dikirim lewat email. Jika
  pengiriman email gagal, akun tetap dibuat dan `invitationSent = false`;
  Admin Sekolah dapat mengirim ulang lewat `POST /user-invitations`. Pengecekan
  password lintas akun beremail sama dilakukan saat pemilik menetapkan password
  di `POST /auth/accept-invitation`, bukan di endpoint ini. Respons menyertakan
  `Location: /api/v1/users?id=<id>`.
- **Authorization:** `super_admin` atau `admin_sekolah` pada sekolah tersebut.
  `admin_sekolah` tidak boleh menetapkan peran `super_admin` (`403`).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | ID sekolah tujuan |

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| name | yes | string | 1–100 karakter setelah trim |
| email | yes | string | `[Target]` Format valid, maks 254, unik per sekolah (aktif, case-insensitive). Wajib ada; wali tanpa email belum dibuatkan akun |
| roles | yes | string[] | Minimal satu; hanya enam peran; duplikat dihapus |

### Request Body

```json
{
  "name": "Budi",
  "email": "budi@sekolah.id",
  "roles": ["guru"]
}
```

### Responses

**201 Created** — `Location: /api/v1/users?id=<id>`.

```json
{
  "data": {
    "id": "uuid",
    "name": "Budi",
    "email": "budi@sekolah.id",
    "roles": ["guru"],
    "status": "invited",
    "invitationSent": true
  }
}
```

**400 Bad Request** — validasi field.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "roles", "message": "minimal satu peran" }] } }
```

**403 Forbidden** — bukan admin sekolah, atau eskalasi peran.

```json
{ "error": { "code": "FORBIDDEN", "message": "Admin Sekolah tidak boleh menetapkan peran super_admin" } }
```

**404 Not Found** — sekolah tidak ada.

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

**409 Conflict** — email sudah dipakai.

```json
{ "error": { "code": "CONFLICT", "message": "email sudah dipakai" } }
```

## POST /api/v1/user-invitations?schoolId= `[Target]`

- **Notes:** Mengirim atau mengirim ulang email undangan aktivasi akun.
  Endpoint menerima daftar `userIds`, atau `sendToAllInvited = true` untuk
  mengirim ke semua akun berstatus `invited` di sekolah tersebut. Untuk setiap
  akun, server membuat token undangan baru, membuat token undangan lama tidak
  berlaku, lalu mengirim email berisi tautan set password. Hanya akun
  `invited`, belum di-soft-delete, dan berasal dari sekolah itu yang diproses.
  Setiap pengiriman dicatat di audit log.
- **Authorization:** `super_admin` atau `admin_sekolah` pada sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | ID sekolah |

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| userIds | kondisional | uuid[] | Wajib bila `sendToAllInvited` tidak true; maks 100; duplikat dihapus |
| sendToAllInvited | no | boolean | Default `false`; bila true, kirim ke semua akun `invited` di sekolah |

### Request Body

```json
{ "userIds": ["uuid"], "sendToAllInvited": false }
```

### Responses

**202 Accepted** — permintaan diproses; ringkasan per akun.

```json
{
  "data": {
    "requested": 2,
    "sent": 1,
    "failed": 1,
    "skipped": 0
  }
}
```

**400 Bad Request** — tidak ada penerima, `userIds` lebih dari 100, atau field
tidak valid.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "userIds", "message": "wajib diisi bila sendToAllInvited false" }] } }
```

**403 Forbidden** — bukan Admin Sekolah pada sekolah itu.

**404 Not Found** — sekolah tidak ada.

## PATCH /api/v1/users?id=

- **Notes:** Mengubah sebagian data pengguna pada konteks sekolah. Bila
  `schoolId` tidak dikirim, sekolah ditentukan dari membership pertama pengguna.
  Minimal satu field harus diisi. `admin_sekolah` tidak boleh mengubah akun
  `super_admin` maupun menetapkan peran `super_admin`.
- **Authorization:** `super_admin`, atau `admin_sekolah` pada sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID pengguna |
| schoolId | no | uuid | Konteks sekolah; default membership pertama pengguna |

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| name | no | string | 1–100 karakter bila dikirim |
| email | no | string | `[Target]` Format valid, unik per sekolah (aktif) |
| roles | no | string[] | Minimal satu; enam peran; menggantikan seluruh peran pada keanggotaan itu |
| status | no | string | `active` / `inactive`; akun `invited` menjadi `active` hanya lewat aktivasi undangan |

### Request Body

```json
{ "name": "Budi Santoso", "roles": ["guru", "wali_siswa"] }
```

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "name": "Budi Santoso",
    "email": "budi@sekolah.id",
    "roles": ["guru", "wali_siswa"],
    "status": "active"
  }
}
```

**400 Bad Request** — tidak ada field berubah atau validasi gagal.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "body", "message": "tidak ada field yang diubah" }] } }
```

**403 Forbidden** — bukan admin, mengubah Super Admin, atau eskalasi peran.

```json
{ "error": { "code": "FORBIDDEN", "message": "Admin Sekolah tidak dapat mengubah Super Admin" } }
```

**404 Not Found** — pengguna tidak ditemukan sebagai anggota sekolah.

```json
{ "error": { "code": "NOT_FOUND", "message": "pengguna tidak ditemukan" } }
```

**409 Conflict** — email sudah dipakai.

```json
{ "error": { "code": "CONFLICT", "message": "email sudah dipakai" } }
```

## DELETE /api/v1/users?id=

- **Notes:** Menonaktifkan pengguna (soft delete): `deleted_at` diisi,
  `status = inactive`, dan seluruh sesi pengguna dihapus. Bila `schoolId` tidak
  dikirim, sekolah ditentukan dari membership pertama pengguna. Akun
  `super_admin` tidak boleh dinonaktifkan oleh `admin_sekolah`. Admin terakhir
  yang aktif pada sekolah tidak boleh dinonaktifkan (`409`).
- **Authorization:** `super_admin`, atau `admin_sekolah` pada sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID pengguna |
| schoolId | no | uuid | Konteks sekolah; default membership pertama pengguna |

### Responses

**204 No Content** — pengguna dinonaktifkan, tanpa body.

**400 Bad Request** — `id` tidak valid.

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Data tidak valid", "details": [{ "field": "id", "message": "format id tidak valid" }] } }
```

**403 Forbidden** — bukan admin, atau menonaktifkan Super Admin.

```json
{ "error": { "code": "FORBIDDEN", "message": "Admin Sekolah tidak dapat menonaktifkan Super Admin" } }
```

**404 Not Found** — pengguna tidak ditemukan sebagai anggota sekolah.

```json
{ "error": { "code": "NOT_FOUND", "message": "pengguna tidak ditemukan" } }
```

**409 Conflict** — admin terakhir tidak boleh dinonaktifkan.

```json
{ "error": { "code": "CONFLICT", "message": "admin terakhir tidak boleh dinonaktifkan" } }
```

---

## GET /api/v1/audit-logs `[Target]`

- **Notes:** Menampilkan audit log akses data. Mencatat aksi ubah/hapus semua
  peran dan baca lintas sekolah oleh Super Admin. Baca biasa pengguna sekolah
  tidak dicatat. Endpoint read-only; tidak ada endpoint ubah/hapus.
- **Authorization:** `admin_sekolah` hanya untuk sekolahnya; `super_admin`
  untuk semua sekolah.
- **Headers:** `Authorization: Bearer <token>`.

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | ya untuk `admin_sekolah`; opsional untuk `super_admin` | uuid | Sekolah target; `admin_sekolah` hanya boleh sekolahnya |
| page | no | integer | Default 1 |
| per_page | no | integer | Default 20, maks 100 |
| action | no | string | Filter aksi, mis. `user.create` |
| actorId | no | uuid | Filter aktor |
| from | no | ISO-8601 | Batas awal `createdAt` |
| to | no | ISO-8601 | Batas akhir `createdAt` |

### Response Item

| Field | Type | Notes |
|---|---|---|
| id | string | ID log |
| actorUserId | string \| null | Aktor; null untuk aksi sistem |
| actorSchoolId | string \| null | Sekolah asal aktor; null untuk Super Admin |
| action | string | Mis. `student.read` |
| resourceType | string | Mis. `student`, `user`, `school` |
| resourceId | string \| null | ID resource |
| targetSchoolId | string \| null | Sekolah tempat data berada |
| result | string | `success`, `denied`, `failed` |
| ipAddress | string \| null | IP klien |
| userAgent | string \| null | User agent klien |
| metadata | object | Detail tambahan tanpa data sensitif |
| createdAt | string | ISO-8601 UTC |

### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "uuid",
      "actorUserId": "uuid",
      "actorSchoolId": null,
      "action": "student.read",
      "resourceType": "student",
      "resourceId": "uuid",
      "targetSchoolId": "uuid",
      "result": "success",
      "ipAddress": "203.0.113.10",
      "userAgent": "Mozilla/5.0",
      "metadata": {},
      "createdAt": "2026-12-13T03:41:00Z"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

**403 Forbidden** — `admin_sekolah` meminta sekolah lain.

```json
{ "error": { "code": "FORBIDDEN", "message": "Tidak berwenang" } }
```

**400 Bad Request** — query tidak valid.

---

## 4. Matriks Otorisasi Ringkas

| Endpoint | Public | Semua login | Anggota sekolah | Admin Sekolah | Super Admin |
|---|---|---|---|---|---|
| POST `/auth/login` | ya | — | — | — | — |
| POST `/auth/logout` | — | ya | — | — | — |
| POST `/auth/change-password` | — | ya | — | — | — |
| POST `/auth/forgot-password` | ya | — | — | — | — |
| POST `/auth/reset-password` | ya (token) | — | — | — | — |
| POST `/auth/accept-invitation` | ya (token) | — | — | — | — |
| GET `/auth/me` | — | ya | — | — | — |
| GET `/modules` | — | — | — | — | ya |
| GET `/schools` (list) | — | — | — | — | ya |
| GET `/schools?id=` | — | — | ya | ya | ya |
| POST `/schools` | — | — | — | — | ya |
| PATCH `/schools?id=` | — | — | — | ya (tanpa `status`) | ya |
| GET `/school-modules` | — | — | ya | ya | ya |
| PUT `/school-modules` | — | — | — | — | ya |
| GET `/users` | — | — | — | ya | ya |
| POST `/users` | — | — | — | ya | ya |
| POST `/user-invitations?schoolId=` | — | — | — | ya | ya |
| PATCH `/users?id=` | — | — | — | ya | ya |
| DELETE `/users?id=` | — | — | — | ya | ya |
| GET `/audit-logs?schoolId=` | — | — | — | ya (sekolahnya) | ya |

## 5. Konsistensi terhadap Implementasi

- Error dan envelope mengikuti `shared/error.rs` dan `shared/response.rs`:
  `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401), `FORBIDDEN` (403),
  `NOT_FOUND` (404), `CONFLICT` (409), `INTERNAL_ERROR` (500).
- Token disimpan sebagai hash (`platform/auth.rs`, `sessions.token_hash`).
- `temporaryPassword` adalah perilaku backend berjalan dan **digantikan** pada
  target: akun baru berstatus `invited`, tidak punya password, dan pemilik
  menetapkan password lewat `POST /auth/accept-invitation`. `POST /users` hanya
  mengembalikan `invitationSent`.
- `DELETE /users` adalah soft delete dan menghapus sesi, bukan menghapus baris
  `users`.

## 6. Bagian yang Masih Open

| Hal | Perilaku Sprint 1 | Status |
|---|---|---|
| Mekanisme autentikasi final | Bearer token opaque; hash di DB | Terjawab (Q-MN1-1) |
| Satu akun multi-sekolah + sekolah aktif | `[Target]` Satu akun satu sekolah; login email + password; tidak ada pemilih sekolah | Terjawab (Q-MN1-2), belum diimplementasikan |
| Email boleh sama | `[Target]` Email unik per sekolah; password antar-akun beremail sama wajib berbeda | Terjawab, belum diimplementasikan |
| Ganti password login pertama | Diganti alur undangan: akun `invited` menetapkan password lewat `POST /auth/accept-invitation`; `change-password` untuk penggantian biasa | Terjawab, belum diimplementasikan |
| Kebijakan password | `[Target]` Min 10, huruf besar/kecil, angka, karakter khusus | Terjawab, belum diimplementasikan |
| Lupa password lewat email | `[Target]` `forgot-password` + `reset-password`; token per akun, sekali pakai | Terjawab, belum diimplementasikan |
| Penyedia email (undangan + reset) | Belum dipilih; alamat pengirim dan template belum ada | Open (Q-MN1-9) |
| Masa berlaku token reset | Usulan 60 menit; rate limit belum ditentukan | Perlu konfirmasi (Q-MN1-10, Q-MN1-13) |
| Masa berlaku token undangan | Usulan 7 hari; kirim ulang membatalkan token lama | Perlu konfirmasi (Q-MN1-12) |
| Hak akses `staf` per modul | Mengikuti penugasan; rincian belum ada | Open (Q-MN1-11) |
| Wali murid tanpa email | Data dimaster; akun baru dibuat setelah email diisi | Terjawab |
| Kustomisasi peran | Enam peran tetap (CHECK), termasuk `staf` | Terjawab (Q-MN1-3): tidak dikustomisasi |
| Super Admin ke data operasional sekolah | `[Target]` Akses penuh; baca lintas sekolah dicatat audit log | Terjawab (Q-MN1-4), belum diimplementasikan |
| Admin Sekolah mengubah status sekolah | Server menolak `403`; hanya Super Admin, karena status menentukan akses layanan sekolah | Terjawab (Q-MN1-5) |
| Audit log | `[Target]` Tabel + endpoint baca; menu Admin Sekolah disembunyikan | Terjawab, belum diimplementasikan |
| Retensi audit log | Belum ada kebijakan | Open (Q-MN1-14) |
| Undangan/aktivasi akun via email | `[Target]` akun `invited` + token undangan; `POST /auth/accept-invitation`; kirim ulang via `POST /user-invitations` | Terjawab, belum diimplementasikan |
| Verifikasi email / MFA | Tidak ada | Open (Q-MN1-17) |
| Modul nonaktif: `403` vs `404` | Belum ada guard endpoint modul bisnis; `PUT /school-modules` menolak kode tak dikenal dengan `400` | Open (Q-MN1-18) |
| Pengelolaan katalog modul | Hanya `GET /modules`; katalog di-seed | Open (Q-MN1-19) |
| Paket/layanan & penagihan | Tidak ada endpoint/tabel | Open (Q-MN1-6) |
| Batas admin terakhir via `PATCH status=inactive` | Guard admin terakhir hanya diterapkan pada `DELETE /users`; `PATCH` belum memeriksanya | Perlu keputusan (Q-MN1-20) |
| Sumber hak Super Admin platform | Ditentukan oleh `users.is_super_admin` (bootstrap). Menetapkan peran `super_admin` pada membership tidak otomatis menjadikan akun Super Admin platform | Perlu keputusan (Q-MN1-21) |
