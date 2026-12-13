# Data Model — Sprint 1 (MN2 Master Siswa)

> **Status:** Proposal. Belum ada MoM/notulen. Model ini diturunkan dari
> `MN2-Master-Siswa/README.md`, `Sprints/Sprint_1/README.md`, `MoM.md`, dan
> mengikuti pola nyata backend platform (PostgreSQL, `schools`, `users`,
> `memberships`, envelope/soft-delete pada `MN1-Platform-Foundation`).
> Field yang belum diputuskan ditandai **Open**.

## Konteks Platform

- Database: PostgreSQL. Semua perubahan schema lewat migrasi bernomor
  (contoh pola: `backend/migrations/0001_init.sql`).
- Identifier: `uuid` (PK), dibuat di aplikasi.
- Waktu: `TIMESTAMPTZ`, default `now()`.
- Nama kolom DB `snake_case`; JSON API `camelCase`.
- Isolasi tenant per sekolah: setiap baris siswa terikat ke satu `school_id`.
- Pola penghapusan platform memakai `deleted_at` + `status`. Pada sprint ini
  `DELETE /students` didefinisikan sebagai **nonaktifkan** (`status='inactive'`),
  bukan hapus permanen (lihat Open Question "hard vs soft delete").

## Entities

### Student (`students`)

Entitas data induk siswa. Satu baris mewakili satu siswa di satu sekolah.

| Field | DB Column | Type | Constraints | Notes |
|---|---|---|---|---|
| id | `id` | uuid | PK, not null | Dibuat aplikasi (`Uuid::new_v4`). Identifier stabil untuk modul lain. |
| schoolId | `school_id` | uuid | FK `schools(id)`, not null, `ON DELETE CASCADE` | Pemilik data. Wajib untuk isolasi tenant. |
| fullName | `full_name` | text | not null, 1–150 karakter (proposal) | Nama lengkap siswa. |
| nis | `nis` | text | nullable (proposal), ≤ 30 karakter | Nomor Induk Siswa. Unik per sekolah **jika diisi** (proposal, Open). |
| nisn | `nisn` | text | nullable (proposal), ≤ 30 karakter | Nomor Induk Siswa Nasional. Unik per sekolah **jika diisi** (proposal, Open). |
| gender | `gender` | text | not null, CHECK `IN ('male','female')` | Jenis kelamin. Nilai wire: `male` / `female`. |
| birthDate | `birth_date` | date | not null | Format API `YYYY-MM-DD`. |
| status | `status` | text | not null, default `'active'`, CHECK `IN ('active','inactive')` | `inactive` = dinonaktifkan, jejak tetap tersimpan. |
| userId | `user_id` | uuid | nullable, FK `users(id)`, `ON DELETE SET NULL` | Tautan ke akun pengguna sekolah yang sama (**proposal**). Null bila belum ditautkan. |
| createdAt | `created_at` | timestamptz | not null, default `now()` | |
| updatedAt | `updated_at` | timestamptz | not null, default `now()` | Diperbarui tiap perubahan. |

**Field minimum proposal.** Hanya `fullName`, `gender`, `birthDate`, `status`
yang diusulkan wajib. Kewajiban `nis`/`nisn` masih **Open** (Q-MN2-2 / A-02);
pada kontrak ini keduanya opsional.

**Field final masih Open.** Daftar field belum final (Q-MN2-1 / A-01). Field
tambahan di luar tabel ini (kelas/rombel, alamat, foto, dokumen, wali) belum
dimasukkan.

## Relations

- `School` 1—N `Student` (`students.school_id` → `schools.id`).
  Setiap siswa milik tepat satu sekolah.
- `User` 0..1—1 `Student` (`students.user_id` → `users.id`, nullable).
  Satu siswa dapat ditautkan ke paling banyak satu akun pengguna; satu akun
  dalam konteks sekolah yang sama diasumsikan menaut ke satu siswa
  (**proposal**, belum final). Tidak ada constraint unik pada `user_id` di
  sprint ini karena keputusan masih **Open**.
- Relasi **wali siswa** ↔ siswa **belum diputuskan** (Q-MN2-4 / A-03).
  Tidak ada tabel relasi wali pada sprint ini. Bila nanti diputuskan
  banyak-ke-banyak, perlu entitas jembatan terpisah (mis.
  `student_guardians`) di sprint lanjutan.
- Relasi **kelas/rombel** **belum diputuskan** (Q-MN2-3); master kelas belum
  ada di README. Tidak dimodelkan di sprint ini.

```mermaid
erDiagram
    SCHOOLS ||--o{ STUDENTS : "memiliki"
    USERS   |o--o| STUDENTS : "ditautkan (proposal)"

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
    STUDENTS {
        uuid id PK
        uuid school_id FK
        text full_name
        text nis
        text nisn
        text gender
        date birth_date
        text status
        uuid user_id FK "nullable, proposal"
        timestamptz created_at
        timestamptz updated_at
    }
```

## Indexes

| Index | Definisi | Alasan |
|---|---|---|
| PK | `students(id)` | Lookup detail per id. |
| Tenant | `students(school_id)` | Semua query difilter `school_id`; mendukung list & isolasi tenant. |
| Unik NIS aktif | `UNIQUE (school_id, nis) WHERE nis IS NOT NULL AND status = 'active'` | Cegah duplikasi NIS per sekolah untuk data aktif (proposal). |
| Unik NISN aktif | `UNIQUE (school_id, nisn) WHERE nisn IS NOT NULL AND status = 'active'` | Cegah duplikasi NISN per sekolah untuk data aktif (proposal). |
| Pencarian | `students(school_id, lower(full_name))` atau index trigram pada `full_name` | Mendukung pencarian nama (`search`) per sekolah. Pilihan teknis **Open** (trigram vs btree lower). |
| Tautan akun | `students(user_id) WHERE user_id IS NOT NULL` | Mempercepat pencarian siswa berdasarkan akun (proposal). |

Catatan index unik parsial:
- Definisi "aktif" pada index unik di atas dimaknai `status = 'active'`.
  Alternatif `deleted_at IS NULL` (pola platform) dapat dipakai bila
  keputusan hard/soft delete berubah. **Open.**
- Bila kelak `nis`/`nisn` diputuskan wajib, index parsial `WHERE nis IS NOT NULL`
  disederhanakan menjadi `UNIQUE (school_id, nis)`.

## Dampak Isolasi Tenant

- Semua query baca/tulis **wajib** menyertakan `school_id` dari konteks
  permintaan (bukan dari body).
- Detail/ubah/hapus dengan `id` dari sekolah lain harus menghasilkan `404`
  (bukan `403`), agar keberadaan data sekolah lain tidak bocor.
- Pemeriksaan keanggotaan & peran dilakukan di server memakai `Identity`
  (`is_member`, `has_role`, `is_school_admin`) seperti modul `user`.

## Catatan Migrasi (usulan, bukan implementasi)

- File migrasi baru bernomor, mis. `0002_students.sql`, tidak mengubah
  `0001_init.sql`.
- `gender` dan `status` memakai `CHECK` agar konsisten dengan enum wire.
- `birth_date` bertipe `DATE` (bukan timestamp).
- Tidak ada seed data pada sprint ini.
