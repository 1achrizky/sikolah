# Data Model — Sprint 1 Master Guru (MN3)

> **Status:** Proposal. Field minimum dan aturan NIP belum final (lihat bagian Open).
> Mengikuti pola tabel nyata di `backend/migrations/0001_init.sql`: UUID PK,
> `created_at`/`updated_at` bertipe `TIMESTAMPTZ`, dan isolasi tenant lewat
> `school_id`. Penonaktifan memakai `status`, bukan `deleted_at` (lihat catatan).

## Entities

### teachers

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK, not null | Dibuat server (`gen_random_uuid()` / UUID v4). Identifier stabil untuk modul lain. |
| school_id | uuid | FK `schools(id)` ON DELETE CASCADE, not null | Tenant pemilik data. Wajib ada di setiap query. |
| full_name | text | not null, panjang 1..100 setelah trim | Nama lengkap guru. |
| nip | text | nullable, max 100 | Nomor Induk Pegawai. Unik per sekolah bila diisi (proposal). |
| gender | text | not null, CHECK (`male`, `female`) | Jenis kelamin. Nilai enum huruf kecil sesuai kontrak JSON. |
| status | text | not null, default `active`, CHECK (`active`, `inactive`) | Status siklus hidup data. |
| user_id | uuid | nullable, FK `users(id)` ON DELETE SET NULL | Tautan ke akun pengguna sekolah yang sama (proposal). |
| created_at | timestamptz | not null, default `now()` | |
| updated_at | timestamptz | not null, default `now()` | Diperbarui setiap PATCH. |

Catatan:
- Kolom DB memakai `snake_case`; payload JSON memakai `camelCase`
  (`schoolId`, `fullName`, `userId`, `createdAt`, `updatedAt`).
- `user_id` bersifat nullable dan belum wajib. Bila diisi, server wajib
  memverifikasi bahwa user tersebut adalah anggota sekolah yang sama
  (`memberships.school_id = teachers.school_id`).
- DELETE berarti **nonaktifkan** (`status = 'inactive'`), bukan hapus permanen.
  Jejak tetap tersimpan dan data nonaktif masih dapat dibaca melalui filter
  `status=inactive`. Kolom `deleted_at` tidak dipakai pada entitas ini agar
  tidak ada dua makna "tidak aktif".

## Relations

- **School 1—N Teacher**: satu sekolah memiliki banyak guru; `teachers.school_id`
  → `schools.id`.
- **User 0..1—1 Teacher (proposal)**: satu guru dapat ditautkan ke paling banyak
  satu akun pengguna; satu akun pengguna paling banyak tertaut ke satu data guru
  pada sekolah yang sama. Belum final (Q-MN3 / A-01).
- **Mata pelajaran**: relasi guru ↔ mata pelajaran **belum diputuskan**
  (Q-MN3-3). Tidak dimodelkan pada sprint ini; tidak ada tabel/junction mapel.

```mermaid
erDiagram
    SCHOOLS ||--o{ TEACHERS : "memiliki"
    USERS ||--o| TEACHERS : "ditautkan (proposal)"

    SCHOOLS {
        uuid id PK
        text name
        text slug
        text status
    }
    USERS {
        uuid id PK
        text name
        text email
        boolean is_super_admin
        text status
    }
    TEACHERS {
        uuid id PK
        uuid school_id FK
        text full_name
        text nip
        text gender
        text status
        uuid user_id FK "nullable"
        timestamptz created_at
        timestamptz updated_at
    }
```

## Indexes

| Index | Definisi | Alasan |
|---|---|---|
| `teachers_pkey` | PRIMARY KEY (`id`) | Lookup by id. |
| `teachers_school_idx` | (`school_id`) | Isolasi tenant & list per sekolah. |
| `teachers_school_nip_active_idx` | UNIQUE (`school_id`, `nip`) WHERE `nip IS NOT NULL AND status = 'active'` | NIP unik per sekolah untuk data aktif (proposal). Duplikasi → 409. |
| `teachers_school_status_idx` | (`school_id`, `status`) | Filter status pada list. |
| `teachers_name_search_idx` | (`school_id`, `lower(full_name)`) | Mendukung pencarian nama (ILIKE / prefix). |

Catatan implementasi: pencarian memakai `full_name ILIKE '%' || $search || '%'`
mengikuti pola `users`; index di atas membantu filter tenant + status. Bila
volume data besar, pertimbangkan `pg_trgm` (Open, di luar sprint ini).

## Open (belum final)

- **Field final guru** (Q-MN3-1 / A-01): field minimum di atas masih proposal.
- **Kewajiban NIP** (Q-MN3-2 / A-02): saat ini nullable; unik per sekolah bila diisi.
- **Relasi mata pelajaran** (Q-MN3-3 / A-03): belum diputuskan, belum dimodelkan.
- **Multi-sekolah** (Q-MN3-4): apakah satu guru boleh punya banyak baris/school.
- **Impor massal, foto, dokumen** (Q-MN3-5): belum dimodelkan.
- **Hard vs soft delete** (Q-MN3-6): proposal memakai nonaktifkan (`status`), tanpa hapus permanen.
- **Siapa boleh lihat/ubah** (Q-MN3-7): lihat `API_Contract.md`.
