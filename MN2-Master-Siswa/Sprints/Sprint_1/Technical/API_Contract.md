# API Contract — Sprint 1 (MN2 Master Siswa)

> **Status:** Proposal. Belum ada MoM/notulen dan belum ada endpoint `students`
> di backend nyata. Kontrak ini mengikuti pola platform yang sudah berjalan
> (`backend/src/router.rs`, `shared/response.rs`, `shared/error.rs`,
> `module/user`) dan ditandai **Open** pada bagian yang belum diputuskan.
> Bahasa dokumen: Indonesia. Wire format JSON `camelCase`, kolom DB
> `snake_case`.

## Konvensi Umum

- **Base path:** `/api/v1`.
- **Identifier** lewat query parameter (`id`, `schoolId`), **bukan** path
  parameter. Ini pilot konvensi (A-05, menunggu evaluasi pengguna).
- **Autentikasi:** `Authorization: Bearer <token>` (sesi platform, `require_auth`).
- **Konten:** `Content-Type: application/json` untuk POST/PATCH.
- **Envelope sukses:**
  - Objek: `{ "data": { ... } }`
  - List: `{ "data": [ ... ], "meta": { "page": 1, "per_page": 20, "total": 42 } }`
- **Envelope error:**
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Data tidak valid",
      "details": [{ "field": "fullName", "message": "wajib diisi" }]
    }
  }
  ```
  `code` memakai nilai platform: `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401),
  `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409), `INTERNAL_ERROR` (500).
  `details` hanya ada pada error validasi.
- **Status yang dipakai:** 400, 401, 403, 404, 409 (plus 201/204 untuk sukses).
- **Isolasi tenant:** `schoolId` menentukan konteks sekolah. Ketidakcocokan
  `schoolId` dengan resource → `404` (tidak membocorkan data sekolah lain).
- **Peran:** `super_admin`, `admin_sekolah`, `guru`, `siswa`, `wali_siswa`.
  Ringkasan wewenang sprint ini (proposal, Q-MN2-7 **Open**):
  - `admin_sekolah` (+ `super_admin`): baca & tulis penuh dalam sekolah.
    Akses `super_admin` ke data operasional masih **Open** (Q-MN1-4); kontrak
    ini mengusulkan akses penuh.
  - `guru`: **baca saja** (list + detail), proposal MoM.
  - `siswa`, `wali_siswa`: belum diberi akses pada sprint ini (**Open**).

## 1. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | GET | `/api/v1/students?schoolId=` | CREATE | admin_sekolah, super_admin, guru (read-only, proposal) |
| 2 | POST | `/api/v1/students?schoolId=` | CREATE | admin_sekolah, super_admin |
| 3 | GET | `/api/v1/students?id=&schoolId=` | CREATE | admin_sekolah, super_admin, guru (read-only, proposal) |
| 4 | PATCH | `/api/v1/students?id=&schoolId=` | CREATE | admin_sekolah, super_admin |
| 5 | DELETE | `/api/v1/students?id=&schoolId=` | CREATE | admin_sekolah, super_admin |

> `Status` = `CREATE` karena seluruh endpoint baru untuk modul ini.

## 2. Skema Data Bersama

### StudentResponse

```json
{
  "id": "3f1c2a9e-8b7d-4c6a-9e21-5a0b7c1d2e3f",
  "schoolId": "0b9e6d2a-4f1c-4e77-8a10-2c3d4e5f6a7b",
  "fullName": "Budi Santoso",
  "nis": "2024001",
  "nisn": "0091234567",
  "gender": "male",
  "birthDate": "2010-05-17",
  "status": "active",
  "userId": null,
  "createdAt": "2026-12-09T08:10:00Z",
  "updatedAt": "2026-12-09T08:10:00Z"
}
```

Field `nis`, `nisn`, `userId` dapat `null`. Field lain selalu ada.
Seluruh field ini ada di `Data_Model.md` (`students`).

## 3. Detail Endpoint

## GET /api/v1/students?schoolId=

- **Notes:** Daftar siswa pada satu sekolah dengan pencarian, filter, dan
  pagination. Hanya data `school_id` yang diminta.
- **Authorization:** `admin_sekolah`/`super_admin` penuh; `guru` baca saja
  (proposal). Non-anggota sekolah → `403`.
- **Headers:** `Authorization: Bearer <token>`

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| schoolId | yes | uuid | Konteks sekolah. Wajib. Format uuid valid. |
| page | no | int | Default 1, ≥ 1. |
| per_page | no | int | Default 20, 1–100. |
| search | no | string | ≤ 100 karakter; cocok ke `full_name`, `nis`, `nisn`. |
| gender | no | string | `male` atau `female`. |
| status | no | string | `active` atau `inactive`. Bila kosong → semua status. |

Query di luar daftar ini → `400 VALIDATION_ERROR` (pola `validate_query_keys`).

### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "3f1c2a9e-8b7d-4c6a-9e21-5a0b7c1d2e3f",
      "schoolId": "0b9e6d2a-4f1c-4e77-8a10-2c3d4e5f6a7b",
      "fullName": "Budi Santoso",
      "nis": "2024001",
      "nisn": "0091234567",
      "gender": "male",
      "birthDate": "2010-05-17",
      "status": "active",
      "userId": null,
      "createdAt": "2026-12-09T08:10:00Z",
      "updatedAt": "2026-12-09T08:10:00Z"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

**400 Bad Request**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [{ "field": "schoolId", "message": "format id tidak valid" }]
  }
}
```

**401 Unauthorized** — token tidak ada/kadaluarsa.
**403 Forbidden** — bukan anggota sekolah atau peran tidak berwenang.

## POST /api/v1/students?schoolId=

- **Notes:** Menambah siswa di sekolah `schoolId`. `schoolId` wajib di query;
  body tidak boleh memuat `schoolId`.
- **Authorization:** `admin_sekolah`/`super_admin` di sekolah tersebut.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| fullName | yes | string | 1–150 karakter (trim). |
| nis | no | string | ≤ 30 karakter. Unik per sekolah bila diisi (proposal). |
| nisn | no | string | ≤ 30 karakter. Unik per sekolah bila diisi (proposal). |
| gender | yes | string | `male` atau `female`. |
| birthDate | yes | string | Tanggal valid format `YYYY-MM-DD`. |
| status | no | string | `active` (default) atau `inactive`. |
| userId | no | uuid \| null | Bila diisi, harus akun (membership) di sekolah yang sama. |

Body memakai `deny_unknown_fields`; field tak dikenal → `400`.

### Request Body

```json
{
  "fullName": "Budi Santoso",
  "nis": "2024001",
  "nisn": "0091234567",
  "gender": "male",
  "birthDate": "2010-05-17",
  "status": "active",
  "userId": null
}
```

### Responses

**201 Created** — header `Location: /api/v1/students?id=<uuid>`

```json
{
  "data": {
    "id": "3f1c2a9e-8b7d-4c6a-9e21-5a0b7c1d2e3f",
    "schoolId": "0b9e6d2a-4f1c-4e77-8a10-2c3d4e5f6a7b",
    "fullName": "Budi Santoso",
    "nis": "2024001",
    "nisn": "0091234567",
    "gender": "male",
    "birthDate": "2010-05-17",
    "status": "active",
    "userId": null,
    "createdAt": "2026-12-09T08:10:00Z",
    "updatedAt": "2026-12-09T08:10:00Z"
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
      { "field": "gender", "message": "harus male atau female" },
      { "field": "birthDate", "message": "format harus YYYY-MM-DD" }
    ]
  }
}
```

**401 Unauthorized** — token tidak ada/kadaluarsa.
**403 Forbidden** — bukan admin sekolah; atau `userId` bukan anggota sekolah.
**404 Not Found** — `schoolId` tidak ada; atau `userId` tidak ditemukan di
sekolah tersebut (tidak membocorkan keberadaan akun sekolah lain).
**409 Conflict** — duplikasi NIS/NISN di sekolah yang sama.

```json
{
  "error": {
    "code": "CONFLICT",
    "message": "NIS sudah dipakai di sekolah ini",
    "details": null
  }
}
```

## GET /api/v1/students?id=&schoolId=

- **Notes:** Detail satu siswa. `id` wajib. `schoolId` **opsional**: bila
  dikirim, dipakai untuk validasi silang; jika tidak cocok dengan sekolah data
  siswa → `404`. Bila tidak dikirim, sekolah diambil dari resource.
- **Authorization:** `admin_sekolah`/`super_admin` penuh; `guru` baca saja
  (proposal). Non-anggota sekolah → `403`.
- **Headers:** `Authorization: Bearer <token>`

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | Id siswa. |
| schoolId | no | uuid | Bila diisi, harus sama dengan sekolah data siswa. |

### Responses

**200 OK** — `{ "data": { <StudentResponse> } }` (bentuk sama seperti POST).

**400 Bad Request** — `id`/`schoolId` bukan uuid, atau query tak dikenal.
**401 Unauthorized**.
**403 Forbidden** — bukan anggota sekolah.
**404 Not Found** — id tidak ada, atau `schoolId` tidak cocok.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "siswa tidak ditemukan",
    "details": null
  }
}
```

## PATCH /api/v1/students?id=&schoolId=

- **Notes:** Ubah sebagian data siswa. `id` wajib; `schoolId` opsional untuk
  validasi silang (tidak cocok → `404`). Minimal satu field harus diubah.
  `schoolId` tidak boleh diubah lewat body (perubahan sekolah di luar scope).
- **Authorization:** `admin_sekolah`/`super_admin` di sekolah terkait.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | Id siswa. |
| schoolId | no | uuid | Bila diisi, harus sama dengan sekolah data siswa. |

### Field Rules (semua opsional)

| Field | Required | Type | Notes |
|---|---|---|---|
| fullName | no | string | 1–150 karakter bila dikirim. |
| nis | no | string \| null | ≤ 30 karakter. Unik per sekolah bila diisi. |
| nisn | no | string \| null | ≤ 30 karakter. Unik per sekolah bila diisi. |
| gender | no | string | `male` atau `female`. |
| birthDate | no | string | `YYYY-MM-DD`. |
| status | no | string | `active` atau `inactive`. |
| userId | no | uuid \| null | Akun sekolah sama; `null` melepas tautan. |

### Request Body

```json
{
  "fullName": "Budi Santoso Wijaya",
  "nis": "2024001",
  "status": "active"
}
```

### Responses

**200 OK** — `{ "data": { <StudentResponse> } }`.

**400 Bad Request** — body kosong (tidak ada field), tipe/format salah, field
tak dikenal.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Data tidak valid",
    "details": [{ "field": "body", "message": "tidak ada field yang diubah" }]
  }
}
```

**401 Unauthorized**.
**403 Forbidden** — bukan admin sekolah; atau `userId` bukan anggota sekolah.
**404 Not Found** — id tidak ada / `schoolId` tidak cocok / `userId` tidak ada
di sekolah tersebut.
**409 Conflict** — NIS/NISN baru bentrok dengan siswa aktif lain di sekolah.

## DELETE /api/v1/students?id=&schoolId=

- **Notes:** **Menonaktifkan** siswa (`status='inactive'`), bukan hapus
  permanen. Jejak data tetap tersimpan. `id` wajib; `schoolId` opsional untuk
  validasi silang (tidak cocok → `404`). Idempoten: menonaktifkan siswa yang
  sudah `inactive` tetap `204`.
- **Authorization:** `admin_sekolah`/`super_admin` di sekolah terkait.
- **Headers:** `Authorization: Bearer <token>`

### Query Rules

| Param | Required | Type | Notes |
|---|---|---|---|
| id | yes | uuid | Id siswa. |
| schoolId | no | uuid | Bila diisi, harus sama dengan sekolah data siswa. |

### Responses

**204 No Content** — tanpa body.

**400 Bad Request** — `id`/`schoolId` bukan uuid.
**401 Unauthorized**.
**403 Forbidden** — bukan anggota/ admin sekolah.
**404 Not Found** — id tidak ada / `schoolId` tidak cocok.

## 4. Matriks Error

| Status | code | Kapan |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Parameter/body tidak valid, field tak dikenal, body kosong saat PATCH. |
| 401 | `UNAUTHORIZED` | Token tidak ada, kadaluarsa, atau tidak valid. |
| 403 | `FORBIDDEN` | Bukan anggota sekolah, peran tidak berwenang, `userId` di luar sekolah. |
| 404 | `NOT_FOUND` | Siswa/sekolah/akun tidak ada, atau `schoolId` tidak cocok (anti-bocor). |
| 409 | `CONFLICT` | Duplikasi NIS/NISN pada siswa aktif di sekolah yang sama. |

## 5. Catatan & Open Questions

Hal berikut **belum final** dan tidak mengubah bentuk kontrak sampai diputuskan:

- **Field final siswa** (Q-MN2-1 / A-01). Kontrak memakai field minimum proposal.
- **Kewajiban NIS/NISN** (Q-MN2-2 / A-02). Saat ini opsional; duplikasi 409
  hanya bila diisi.
- **Kelas/rombel** (Q-MN2-3). Belum ada field/relasi.
- **Relasi wali** (Q-MN2-4 / A-03). Belum ada endpoint/field wali.
- **Impor massal** (Q-MN2-5). Tidak ada endpoint impor di sprint ini.
- **Foto/dokumen** (Q-MN2-5). Tidak ada field/upload.
- **Hard vs soft delete** (Q-MN2-6). DELETE = nonaktifkan; hapus permanen tidak
  disediakan.
- **Siapa boleh lihat/ubah** (Q-MN2-7). Proposal: admin tulis, guru baca,
  siswa/wali belum diberi akses.
- **Konvensi query parameter** (A-05). Pilot; bila evaluasi pengguna menolak,
  kontrak dapat berubah ke path parameter.
- **Unik `userId`** dan kemungkinan satu akun ↔ banyak siswa belum diputuskan;
  sprint ini tidak memasang constraint unik pada `user_id`.
