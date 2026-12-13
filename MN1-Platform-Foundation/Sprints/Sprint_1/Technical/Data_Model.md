# Data Model — Sprint 1 (MN1 Platform Foundation)

> **Sprint:** `MN1-Platform-Foundation/Sprints/Sprint_1`
> **Sumber kebenaran:** `backend/migrations/0001_init.sql` dan implementasi
> modul backend Sprint 1.
> **Database:** PostgreSQL 16.
> **Konvensi:** kolom DB `snake_case`; JSON API `camelCase`.
> **Revisi 2026-12-13:** keputusan satu akun satu sekolah, email unik per
> sekolah, dan audit log **belum diimplementasikan**. Bagian yang berubah
> ditandai `[Target]`; skema berjalan masih multi-membership dengan email unik
> global.

## Ringkasan Entitas

| Entitas | Tabel | Fungsi |
|---|---|---|
| Pengguna | `users` | Akun global, termasuk penanda Super Admin |
| Sekolah | `schools` | Data tenant/sekolah |
| Modul | `modules` | Katalog modul platform |
| Keanggotaan | `memberships` | Relasi pengguna ↔ sekolah |
| Peran keanggotaan | `membership_roles` | Peran pengguna pada satu keanggotaan |
| Modul sekolah | `school_modules` | Aktivasi modul per sekolah |
| Sesi | `sessions` | Sesi bearer token (disimpan sebagai hash) |

## Entities

### users

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK | Dibuat aplikasi (`Uuid::new_v4`) |
| school_id | UUID | NULL, FK → `schools(id)` | `[Target]` Sekolah pemilik akun; `NULL` hanya untuk Super Admin |
| name | TEXT | NOT NULL | 1–100 karakter setelah trim |
| email | TEXT | NOT NULL | `[Target]` Unik per sekolah, case-insensitive; disimpan lowercase |
| password_hash | TEXT | NULL | Hash Argon2id; `NULL` selama akun masih `invited`; tidak pernah dikembalikan API |
| password_changed_at | TIMESTAMPTZ | NULL | `[Target]` Diisi saat pemilik menetapkan password lewat undangan/reset/ganti password |
| is_super_admin | BOOLEAN | NOT NULL, DEFAULT FALSE | Penanda Super Admin platform |
| status | TEXT | NOT NULL, DEFAULT `'invited'`, CHECK (`invited`,`active`,`inactive`) | Akun `invited` belum punya password dan tidak bisa login |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |
| deleted_at | TIMESTAMPTZ | NULL | Soft delete; data terhapus disembunyikan dari API |

Catatan:
- `roles` **tidak** disimpan di `users`; peran berasal dari `membership_roles`
  per sekolah.
- Hak **Super Admin platform** berasal dari `users.is_super_admin`, bukan dari
  peran `super_admin` pada `membership_roles`. Peran `super_admin` pada
  membership dapat ditetapkan, tetapi tidak otomatis memberi hak platform.
- `temporaryPassword` dari implementasi berjalan **tidak lagi dipakai** pada
  target. Akun dibuat tanpa password dan pemilik menetapkannya lewat token
  undangan; hanya hash password yang disimpan.
- `[Target]` Satu akun hanya terikat satu sekolah. Email unik per sekolah:
  `UNIQUE (school_id, lower(email))` untuk baris aktif. Email yang sama boleh
  dipakai di sekolah berbeda.
- `[Target]` Password antar-akun dengan email sama **wajib berbeda**. Ini
  bukan constraint DB (hash Argon2 bersalt); ditegakkan aplikasi saat pemilik
  menetapkan password baru dengan memverifikasi password kandidat terhadap
  hash akun lain beremail sama.
- `[Target]` Akun baru berstatus `invited` dengan `password_hash IS NULL`;
  aktivasi lewat token undangan mengisi hash, `password_changed_at`, dan
  mengubah status menjadi `active`. Migrasi akun lama mengisi
  `password_changed_at` dan `status = 'active'` dari data yang ada agar tidak
  dianggap belum aktivasi.
- `[Target]` Password memenuhi kebijakan: minimal 10 karakter, huruf besar,
  huruf kecil, angka, dan karakter khusus.
- `[Target]` Super Admin memiliki `school_id IS NULL`; akun non-Super Admin
  wajib memiliki `school_id` (ditegakkan CHECK).

### schools

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK | Dibuat DB (`gen_random_uuid()`) |
| name | TEXT | NOT NULL | 1–100 karakter setelah trim |
| slug | TEXT | NOT NULL | Unik; URL-friendly: huruf kecil, angka, `-`; maks 100 |
| status | TEXT | NOT NULL, DEFAULT `'active'`, CHECK (`active`,`inactive`) | Hanya Super Admin boleh mengubah |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |

### modules

| Field | Type | Constraints | Notes |
|---|---|---|---|
| code | TEXT | PK | Kode modul, mis. `absensi`, `spp` |
| name | TEXT | NOT NULL | Nama tampilan |
| description | TEXT | NOT NULL, DEFAULT `''` | Deskripsi singkat |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Hanya modul aktif yang tampil di katalog & aktivasi |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |

Katalog di-seed dari README (9 modul): `absensi`, `jadwal`, `master_siswa`,
`master_guru`, `cbt`, `spp`, `penerimaan_siswa_baru`, `eraport`, `assets`.
Pengelolaan katalog
lewat API **Open**.

### memberships

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK | Dibuat aplikasi |
| user_id | UUID | NOT NULL, FK → `users(id)` ON DELETE RESTRICT, UNIQUE | `[Target]` Satu keanggotaan per pengguna |
| school_id | UUID | NOT NULL, FK → `schools(id)` ON DELETE CASCADE | `[Target]` Harus sama dengan `users.school_id` |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |

Constraint: `[Target] UNIQUE (user_id)` — satu pengguna hanya boleh memiliki
satu keanggotaan. Skema berjalan masih `UNIQUE (user_id, school_id)` sehingga
multi-membership masih mungkin; migrasi harus memisahkan akun lama per sekolah.

### membership_roles

| Field | Type | Constraints | Notes |
|---|---|---|---|
| membership_id | UUID | NOT NULL, FK → `memberships(id)` ON DELETE CASCADE, PK komposit | |
| role | TEXT | NOT NULL, PK komposit, CHECK (`super_admin`,`admin_sekolah`,`guru`,`staf`,`siswa`,`wali_siswa`) | Enam peran tetap |

Satu membership dapat memiliki lebih dari satu peran. Enam peran tetap;
kustomisasi peran tidak diizinkan (keputusan 2026-12-13). Peran `staf` untuk
pegawai non-guru dan tidak memberi hak kelola pengguna.

### school_modules

| Field | Type | Constraints | Notes |
|---|---|---|---|
| school_id | UUID | NOT NULL, FK → `schools(id)` ON DELETE CASCADE, PK komposit | |
| module_code | TEXT | NOT NULL, FK → `modules(code)` ON DELETE RESTRICT, PK komposit | |
| enabled | BOOLEAN | NOT NULL, DEFAULT FALSE | Status aktivasi modul untuk sekolah |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | Diperbarui saat toggle |

Baris hanya ada untuk modul yang pernah diatur; modul tanpa baris dianggap
`enabled = false` (LEFT JOIN + COALESCE).

### sessions

| Field | Type | Constraints | Notes |
|---|---|---|---|
| token_hash | TEXT | PK | Hash SHA-256 dari token mentah (base64); token mentah tidak disimpan |
| user_id | UUID | NOT NULL, FK → `users(id)` ON DELETE CASCADE | |
| expires_at | TIMESTAMPTZ | NOT NULL | `now() + TOKEN_TTL_HOURS` (default 24 jam) |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |

Sesi tidak valid bila `expires_at <= now()`, pengguna `deleted_at` terisi, atau
status pengguna bukan `active`. Logout menghapus baris sesi.

### audit_logs `[Target]`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK | Dibuat aplikasi |
| actor_user_id | UUID | NULL, FK → `users(id)` ON DELETE SET NULL | NULL untuk aksi sistem |
| actor_school_id | UUID | NULL, FK → `schools(id)` ON DELETE SET NULL | Sekolah asal aktor; NULL untuk Super Admin |
| action | TEXT | NOT NULL | Mis. `user.create`, `student.read` |
| resource_type | TEXT | NOT NULL | Mis. `user`, `student`, `school` |
| resource_id | UUID | NULL | ID resource yang disentuh |
| target_school_id | UUID | NULL, FK → `schools(id)` ON DELETE SET NULL | Sekolah tempat data berada |
| result | TEXT | NOT NULL, CHECK (`success`,`denied`,`failed`) | Hasil aksi |
| ip_address | TEXT | NULL | IP klien |
| user_agent | TEXT | NULL | User agent klien |
| metadata | JSONB | NOT NULL, DEFAULT `'{}'` | Detail tambahan, tanpa data sensitif |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | Waktu kejadian |

Aturan pencatatan:
- Semua aksi **ubah/hapus** oleh semua peran.
- Semua **baca lintas sekolah oleh Super Admin** (aktor bukan anggota sekolah
  target).
- Baca biasa pengguna sekolah **tidak** dicatat.

Audit log bersifat append-only; tidak ada endpoint ubah/hapus. Retensi belum
ditentukan.

### user_action_tokens `[Target]`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK | Dibuat aplikasi |
| user_id | UUID | NOT NULL, FK → `users(id)` ON DELETE CASCADE | Akun tujuan; satu email dapat punya beberapa akun |
| purpose | TEXT | NOT NULL, CHECK (`invitation`,`password_reset`) | Jenis tautan |
| token_hash | TEXT | NOT NULL, UNIQUE | Hash token; token mentah hanya ada di tautan email |
| expires_at | TIMESTAMPTZ | NOT NULL | Undangan usulan 7 hari; reset usulan 60 menit |
| used_at | TIMESTAMPTZ | NULL | Diisi saat token dipakai; token tidak dapat dipakai ulang |
| requested_ip | TEXT | NULL | IP peminta, untuk rate limit/audit |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT `now()` | |

Aturan:
- Permintaan reset/undangan untuk email dengan beberapa akun membuat satu token
  per akun dan satu email per akun.
- Token kedaluwarsa, sudah dipakai, atau tujuannya tidak cocok → ditolak.
- Kirim ulang undangan membuat token undangan lama akun tersebut tidak berlaku.
- Setelah aktivasi/reset berhasil: `password_changed_at = now()`, semua sesi
  akun dicabut, token lain untuk akun tersebut dihapus.
- Token tidak boleh memberi sesi login langsung.

## Relations

- `[Target]` `users` 1—1 `memberships` (`memberships.user_id`), ON DELETE
  RESTRICT.
- `[Target]` `users.school_id` → `schools(id)`; akun non-Super Admin wajib
  terisi, Super Admin `NULL`.
- `schools` 1—N `memberships` (`memberships.school_id`), ON DELETE CASCADE.
- `memberships` 1—N `membership_roles` (`membership_roles.membership_id`),
  ON DELETE CASCADE.
- `schools` 1—N `school_modules` (`school_modules.school_id`), ON DELETE CASCADE.
- `modules` 1—N `school_modules` (`school_modules.module_code`), ON DELETE
  RESTRICT.
- `users` 1—N `sessions` (`sessions.user_id`), ON DELETE CASCADE.
- `[Target]` `users` 1—N `audit_logs` (`audit_logs.actor_user_id`), ON DELETE
  SET NULL.
- `[Target]` `schools` 1—N `audit_logs` (`audit_logs.target_school_id`),
  ON DELETE SET NULL.
- `[Target]` `users` 1—N `user_action_tokens`
  (`user_action_tokens.user_id`), ON DELETE CASCADE.

## Indexes

| Index | Definisi | Alasan |
|---|---|---|
| `users_school_email_active_idx` `[Target]` | UNIQUE (`school_id`, `lower(email)`) WHERE `deleted_at IS NULL` | Email unik per sekolah |
| `users_school_idx` `[Target]` | (`school_id`) | Daftar pengguna per sekolah |
| `schools_slug_idx` | UNIQUE (`slug`) | Slug sekolah unik + lookup login |
| `schools_name_idx` | (`name`) | Pencarian/filter nama sekolah |
| `memberships_user_idx` `[Target]` | UNIQUE (`user_id`) | Satu keanggotaan per pengguna |
| `memberships_school_idx` | (`school_id`) | Daftar anggota per sekolah |
| `school_modules_school_idx` | (`school_id`) | Daftar modul per sekolah |
| `sessions_user_idx` | (`user_id`) | Hapus sesi saat pengguna dinonaktifkan |
| `sessions` PK | (`token_hash`) | Lookup sesi saat autentikasi |
| `audit_logs_school_time_idx` `[Target]` | (`target_school_id`, `created_at` DESC) | Log per sekolah, terbaru dulu |
| `audit_logs_actor_time_idx` `[Target]` | (`actor_user_id`, `created_at` DESC) | Aktivitas per aktor |
| `user_action_tokens` PK `[Target]` | (`token_hash`) | Lookup token saat aktivasi/reset |
| `user_action_tokens_user_idx` `[Target]` | (`user_id`, `purpose`) | Hapus/invalidasi token per akun |

## Pemetaan Field API (camelCase)

| DB | API | Catatan |
|---|---|---|
| `is_super_admin` | `isSuperAdmin` | |
| `created_at` | `createdAt` | Format ISO-8601 |
| `school_id` | `schoolId` | |
| `school_name` | `schoolName` | Hasil join, bukan kolom `memberships` |
| `module_code` | `code` | Respons memakai `code` |
| `password_hash` | — | Tidak pernah diekspos |
| `token_hash` | — | Tidak pernah diekspos |
| `token` | — | Nilai mentah hanya pada respons login; disimpan sebagai `sessions.token_hash` |
| `is_active` | `isActive` | Status aktif katalog modul |
| `temporary_password` | `temporaryPassword` | Perilaku lama; target menghapusnya dan memakai `invitationSent` |
| `invitation_sent` | `invitationSent` | Boolean hasil pengiriman undangan saat `POST /users` |
| `roles` | `roles` | Agregasi dari `membership_roles`, bukan kolom tunggal |

## ERD

```mermaid
erDiagram
    users ||--o| memberships : "user_id (Target)"
    users ||--o{ sessions : "user_id"
    schools ||--o{ memberships : "school_id"
    schools ||--o{ school_modules : "school_id"
    schools ||--o{ users : "school_id (Target)"
    modules ||--o{ school_modules : "module_code"
    memberships ||--o{ membership_roles : "membership_id"
    users ||--o{ audit_logs : "actor_user_id (Target)"
    users ||--o{ user_action_tokens : "user_id (Target)"
    schools ||--o{ audit_logs : "target_school_id (Target)"

    users {
        uuid id PK
        uuid school_id FK
        text name
        text email
        text password_hash
        timestamptz password_changed_at
        boolean is_super_admin
        text status
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    schools {
        uuid id PK
        text name
        text slug
        text status
        timestamptz created_at
        timestamptz updated_at
    }

    modules {
        text code PK
        text name
        text description
        boolean is_active
        timestamptz created_at
    }

    memberships {
        uuid id PK
        uuid user_id FK
        uuid school_id FK
        timestamptz created_at
    }

    membership_roles {
        uuid membership_id PK, FK
        text role PK
    }

    school_modules {
        uuid school_id PK, FK
        text module_code PK, FK
        boolean enabled
        timestamptz updated_at
    }

    sessions {
        text token_hash PK
        uuid user_id FK
        timestamptz expires_at
        timestamptz created_at
    }

    audit_logs {
        uuid id PK
        uuid actor_user_id FK
        uuid actor_school_id FK
        text action
        text resource_type
        uuid resource_id
        uuid target_school_id FK
        text result
        text ip_address
        text user_agent
        jsonb metadata
        timestamptz created_at
    }

    user_action_tokens {
        uuid id PK
        uuid user_id FK
        text purpose
        text token_hash
        timestamptz expires_at
        timestamptz used_at
        text requested_ip
        timestamptz created_at
    }
```

## Catatan Model yang Masih Open

| Hal | Dampak Model | Status |
|---|---|---|
| Satu akun satu sekolah | `[Target]` `users.school_id` + `UNIQUE (user_id)` pada `memberships`; migrasi akun lama perlu dipisah (Q-MN1-15) | Diputuskan, belum diimplementasikan |
| Password unik per email | `[Target]` Ditegakkan aplikasi (Argon2 bersalt), bukan constraint DB | Diputuskan, belum diimplementasikan |
| Ganti password login pertama | Diganti aktivasi undangan: akun `invited` tanpa password | Diputuskan, belum diimplementasikan |
| Undangan aktivasi akun | `[Target]` `user_action_tokens` purpose `invitation`; satu token per akun; usulan 7 hari (Q-MN1-12) | Diputuskan, belum diimplementasikan |
| Lupa password | `[Target]` `user_action_tokens` purpose `password_reset`; satu token per akun; usulan 60 menit (Q-MN1-10) | Diputuskan, belum diimplementasikan |
| Rate limit undangan/reset | Perlu kolom/tabel pencatat percobaan per email/IP | Open (Q-MN1-13) |
| Kustomisasi peran | `role` dibatasi CHECK enam nilai (termasuk `staf`) | Diputuskan: tidak dikustomisasi |
| Audit log | `[Target]` tabel `audit_logs`; retensi belum ditentukan (Q-MN1-14) | Diputuskan, belum diimplementasikan |
| Wali tanpa email | Tidak ada akun sampai email tersedia; `users.email` NOT NULL | Diputuskan, belum diimplementasikan |
| MFA / verifikasi email | Belum ada kolom/tabel pendukung | Open (Q-MN1-17) |
| Paket/layanan platform | Belum ada tabel paket/langganan | Open (Q-MN1-6) |
| Status modul nonaktif (`403` vs `404`) | Tidak ada kolom tambahan; keputusan guard belum ada | Open (Q-MN1-18) |
| Sumber hak Super Admin platform | `users.is_super_admin` (bootstrap) vs penugasan peran | Open (Q-MN1-21) |
