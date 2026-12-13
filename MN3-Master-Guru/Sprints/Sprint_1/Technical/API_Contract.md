# API Contract — Sprint 1 Master Guru (MN3)

> **Status:** Proposal. Backend belum memiliki modul `teachers`; kontrak ini
> mengikuti pola nyata `backend` (envelope `shared/response.rs`, error
> `shared/error.rs`, serta isolasi tenant seperti modul `user`).
> Semua yang belum diputuskan ditandai **Open**.

## Konvensi Umum

- **Base path:** `/api/v1`.
- **Identifier:** lewat query parameter `id` / `schoolId`, bukan path parameter
  (pilot konvensi, A-05).
- **Auth:** `Authorization: Bearer <token>` (middleware `require_auth`).
- **Content-Type:** `application/json`.
- **JSON** memakai `camelCase`; kolom DB `snake_case`.
- **Peran:** `super_admin`, `admin_sekolah`, `guru`, `siswa`, `wali_siswa`.
  Pada sprint ini hanya `super_admin` dan `admin_sekolah` yang menulis;
  `guru` membaca (proposal, lihat Open). Akses `super_admin` ke data
  operasional sekolah masih **Open** (Q-MN1-4); kontrak ini mengusulkan akses
  penuh.
- **Pagination:** query `page` (default 1), `per_page` (default 20, 1..100),
  `search` (max 100).
- **Envelope sukses:** objek `{ "data": ... }`.
- **Envelope list:** `{ "data": [...], "meta": { "page", "per_page", "total" } }`.
- **Envelope error:** `{ "error": { "code", "message", "details": [{ "field", "message" }] } }`.
  `details` hanya ada pada 400.
- **Kode error:** `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401),
  `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409), `INTERNAL_ERROR` (500).
- **Isolasi tenant:** server selalu memfilter `school_id` dari resource.
  Ketidakcocokan `schoolId` (atau resource bukan milik sekolah) mengembalikan
  **404 NOT_FOUND**, bukan 403, agar tidak membocorkan keberadaan data.

## 1. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | GET | `/api/v1/teachers?schoolId=` | CREATE | Super Admin, Admin Sekolah, Guru (read-only, proposal) |
| 2 | POST | `/api/v1/teachers?schoolId=` | CREATE | Super Admin, Admin Sekolah |
| 3 | GET | `/api/v1/teachers?id=` | CREATE | Super Admin, Admin Sekolah, Guru (read-only, proposal) |
| 4 | PATCH | `/api/v1/teachers?id=` | CREATE | Super Admin, Admin Sekolah |
| 5 | DELETE | `/api/v1/teachers?id=` | CREATE | Super Admin, Admin Sekolah |

## 2. Detail Endpoint

### 1. GET /api/v1/teachers

- **Notes:** Daftar guru dalam satu sekolah dengan pencarian, filter, dan
  pagination. Bila `status` tidak dikirim, semua status dikembalikan. Default
  urut `created_at DESC, id`.
- **Authorization:** anggota sekolah (`super_admin` boleh lintas sekolah);
  `admin_sekolah` dan `guru` hanya sekolahnya. Baca oleh `guru` masih **Open**
  (Q-MN3-7).
- **Headers:** `Authorization: Bearer <token>`

#### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | Wajib. Bila bukan anggota → 403/404 sesuai pola auth. |
| search | no | string | Max 100; cocok pada `fullName` dan `nip`. |
| status | no | string | `active` / `inactive`. |
| gender | no | string | `male` / `female`. |
| page | no | int | Default 1, min 1. |
| per_page | no | int | Default 20, 1..100. |

#### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
      "schoolId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "fullName": "Budi Santoso",
      "nip": "198501012010011001",
      "gender": "male",
      "status": "active",
      "userId": null,
      "createdAt": "2026-12-09T08:00:00Z",
      "updatedAt": "2026-12-09T08:00:00Z"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

**400 Bad Request** (mis. `schoolId` tidak ada / format salah / query tak dikenal)

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [{ "field": "schoolId", "message": "wajib diisi" }]
  }
}
```

**401 / 403**

```json
{ "error": { "code": "FORBIDDEN", "message": "daftar guru hanya untuk anggota sekolah" } }
```

---

### 2. POST /api/v1/teachers

- **Notes:** Membuat data guru baru pada sekolah. `schoolId` wajib. Server
  memvalidasi field, keanggotaan user (bila `userId` diisi), dan duplikasi NIP
  per sekolah (proposal).
- **Authorization:** `super_admin` atau `admin_sekolah` pada sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

#### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | Sekolah tujuan. |

#### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| fullName | yes | string | Trim; 1..100 karakter. |
| nip | no | string\|null | Max 100. Unik per sekolah bila diisi (proposal). |
| gender | yes | string | `male` / `female`. |
| status | no | string | `active` / `inactive`; default `active`. |
| userId | no | uuid\|null | Harus anggota sekolah yang sama; bila tidak → 404. |

#### Request Body

```json
{
  "fullName": "Budi Santoso",
  "nip": "198501012010011001",
  "gender": "male",
  "status": "active",
  "userId": null
}
```

#### Responses

**201 Created** (header `Location: /api/v1/teachers?id=<id>`)

```json
{
  "data": {
    "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
    "schoolId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "fullName": "Budi Santoso",
    "nip": "198501012010011001",
    "gender": "male",
    "status": "active",
    "userId": null,
    "createdAt": "2026-12-09T08:00:00Z",
    "updatedAt": "2026-12-09T08:00:00Z"
  }
}
```

**400 Bad Request**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [
      { "field": "fullName", "message": "wajib diisi" },
      { "field": "gender", "message": "harus male atau female" }
    ]
  }
}
```

**409 Conflict** (NIP sudah dipakai guru aktif di sekolah yang sama)

```json
{ "error": { "code": "CONFLICT", "message": "NIP sudah dipakai di sekolah ini" } }
```

**401 / 403**

```json
{ "error": { "code": "FORBIDDEN", "message": "menambah guru hanya untuk Admin Sekolah" } }
```

**404 Not Found** (sekolah tidak ada, atau `userId` bukan anggota sekolah)

```json
{ "error": { "code": "NOT_FOUND", "message": "sekolah tidak ditemukan" } }
```

---

### 3. GET /api/v1/teachers?id=

- **Notes:** Detail satu guru. `schoolId` opsional untuk validasi silang: bila
  dikirim dan tidak cocok dengan `teachers.school_id`, kembalikan 404.
- **Authorization:** anggota sekolah terkait; `guru` hanya baca (proposal).
- **Headers:** `Authorization: Bearer <token>`

#### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID guru. |
| schoolId | no | uuid | Bila diisi, harus cocok dengan data. |

#### Responses

**200 OK**

```json
{
  "data": {
    "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
    "schoolId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "fullName": "Budi Santoso",
    "nip": "198501012010011001",
    "gender": "male",
    "status": "active",
    "userId": null,
    "createdAt": "2026-12-09T08:00:00Z",
    "updatedAt": "2026-12-09T08:00:00Z"
  }
}
```

**404 Not Found** (tidak ada, atau `schoolId` tidak cocok)

```json
{ "error": { "code": "NOT_FOUND", "message": "guru tidak ditemukan" } }
```

**401 / 403**

```json
{ "error": { "code": "FORBIDDEN", "message": "tidak berwenang mengakses data sekolah ini" } }
```

---

### 4. PATCH /api/v1/teachers?id=

- **Notes:** Mengubah sebagian field. `id` wajib; `schoolId` opsional untuk
  validasi silang. Minimal satu field harus dikirim. NIP divalidasi ulang
  terhadap duplikasi aktif per sekolah.
- **Authorization:** `super_admin` atau `admin_sekolah` pada sekolah data.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

#### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID guru. |
| schoolId | no | uuid | Bila diisi, harus cocok; jika tidak → 404. |

#### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| fullName | no | string | Trim; 1..100. |
| nip | no | string\|null | Max 100; unik per sekolah bila diisi. `null` mengosongkan. |
| gender | no | string | `male` / `female`. |
| status | no | string | `active` / `inactive`. |
| userId | no | uuid\|null | Harus anggota sekolah yang sama; `null` melepas tautan. |

#### Request Body (contoh)

```json
{
  "fullName": "Budi Santoso, S.Pd.",
  "status": "inactive"
}
```

#### Responses

**200 OK** — mengembalikan data terbaru (bentuk sama dengan detail).

```json
{
  "data": {
    "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
    "schoolId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "fullName": "Budi Santoso, S.Pd.",
    "nip": "198501012010011001",
    "gender": "male",
    "status": "inactive",
    "userId": null,
    "createdAt": "2026-12-09T08:00:00Z",
    "updatedAt": "2026-12-09T09:30:00Z"
  }
}
```

**400 Bad Request**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [{ "field": "body", "message": "tidak ada field yang diubah" }]
  }
}
```

**404 Not Found**

```json
{ "error": { "code": "NOT_FOUND", "message": "guru tidak ditemukan" } }
```

**409 Conflict**

```json
{ "error": { "code": "CONFLICT", "message": "NIP sudah dipakai di sekolah ini" } }
```

**401 / 403**

```json
{ "error": { "code": "FORBIDDEN", "message": "mengubah guru hanya untuk Admin Sekolah" } }
```

---

### 5. DELETE /api/v1/teachers?id=

- **Notes:** Menonaktifkan guru: set `status = 'inactive'`. Data tidak muncul
  sebagai guru aktif, tetapi tetap tersimpan dan masih dapat dibaca melalui
  filter `status=inactive`. Tidak ada body respons. Bersifat idempoten: data
  yang sudah nonaktif tetap menghasilkan `204`.
- **Authorization:** `super_admin` atau `admin_sekolah` pada sekolah data.
- **Headers:** `Authorization: Bearer <token>`

#### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | ID guru. |
| schoolId | no | uuid | Bila diisi, harus cocok; jika tidak → 404. |

#### Responses

**204 No Content** — tanpa body.

**404 Not Found** (tidak ada / `schoolId` tidak cocok)

```json
{ "error": { "code": "NOT_FOUND", "message": "guru tidak ditemukan" } }
```

**401 / 403**

```json
{ "error": { "code": "FORBIDDEN", "message": "menonaktifkan guru hanya untuk Admin Sekolah" } }
```

## 3. Pemetaan Field → Data Model

| Field kontrak | Kolom `teachers` |
|---|---|
| id | id |
| schoolId | school_id |
| fullName | full_name |
| nip | nip |
| gender | gender |
| status | status |
| userId | user_id |
| createdAt | created_at |
| updatedAt | updated_at |

## 4. Open (belum final)

- Field final guru dan kewajiban NIP (Q-MN3-1, Q-MN3-2 / A-01, A-02).
- Apakah `guru` boleh melihat daftar/detail guru lain (Q-MN3-7 / A-06).
- Relasi mata pelajaran (Q-MN3-3 / A-03) — belum ada endpoint.
- Multi-sekolah (Q-MN3-4), impor massal/foto/dokumen (Q-MN3-5).
- Hard vs soft delete (Q-MN3-6): proposal nonaktifkan (`status`), tanpa hapus permanen.
- Konvensi query parameter `id`/`schoolId` menunggu evaluasi (A-05).
