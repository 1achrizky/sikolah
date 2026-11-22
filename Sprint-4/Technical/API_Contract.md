# API Contract — Sprint 4: Penerimaan Siswa Baru

> **Status:** Proposal — belum disetujui. Alur publik, status, dan field formulir masih **Open**.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** endpoint publik tanpa autentikasi; endpoint admin mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 4

| No | Kelompok | Method | Endpoint | Fungsi | Akses |
|---|---|---|---|---|---|
| 1 | Publik | `GET` | `/api/v1/public/admissions/info?schoolSlug={schoolSlug}` | Informasi pendaftaran | Public |
| 2 | Publik | `POST` | `/api/v1/public/admissions?schoolSlug={schoolSlug}` | Kirim pendaftaran | Public |
| 3 | Pendaftaran | `GET` | `/api/v1/admissions?schoolId={schoolId}` | Daftar pendaftar | Admin Sekolah / Super Admin (jika diizinkan) |
| 4 | Pendaftaran | `GET` | `/api/v1/admissions?id={admissionId}` | Detail pendaftar | Admin Sekolah / Super Admin (jika diizinkan) |
| 5 | Pendaftaran | `PATCH` | `/api/v1/admissions?id={admissionId}` | Ubah data pendaftar | Admin Sekolah |
| 6 | Pendaftaran | `POST` | `/api/v1/admissions/decision?id={admissionId}` | Keputusan penerimaan | Admin Sekolah |
| 7 | Pendaftaran | `POST` | `/api/v1/admissions/convert?id={admissionId}` | Konversi menjadi siswa | Admin Sekolah |

**Catatan:**
- Seluruh endpoint pada tabel di atas masih berstatus **Proposal**.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 4.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Endpoint publik mengidentifikasi sekolah melalui query `schoolSlug`.
- Endpoint admin mengirim scope sekolah melalui query `schoolId` pada operasi list dan create.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/keputusan/konversi, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404`.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Segmen aksi `decision` dan `convert` bersifat statis.
- Semua endpoint admin wajib memeriksa keanggotaan sekolah.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- `schoolSlug` berasal dari data sekolah pada Sprint 1.
- Status pendaftaran proposal: `submitted`, `under_review`, `accepted`, `rejected`, `waitlisted`, `converted`, `withdrawn`.

---

## 1. Informasi Pendaftaran Publik

- **Method:** `GET`
- **Path:** `/api/v1/public/admissions/info`
- **Query wajib:** `schoolSlug`
- **Auth:** Public
- **Response `200`:**

```json
{
  "data": {
    "schoolName": "SMA Contoh",
    "isOpen": true,
    "period": { "from": "2026-05-01", "to": "2026-06-30" },
    "requirements": ["Dokumen persyaratan belum ditentukan"]
  }
}
```

- **Aturan:** hanya sekolah aktif yang dapat menampilkan informasi pendaftaran.
- **Error:** `404` sekolah tidak ditemukan atau tidak aktif.
- **Open:** periode, persyaratan, dan teks pengumuman belum ditentukan.

## 2. Kirim Pendaftaran

- **Method:** `POST`
- **Path:** `/api/v1/public/admissions`
- **Query wajib:** `schoolSlug`
- **Auth:** Public
- **Request proposal:**

```json
{
  "fullName": "Nama Calon Siswa",
  "gender": "male",
  "birthDate": "2010-01-31",
  "guardianName": "Nama Wali",
  "guardianPhone": "08123456789",
  "guardianEmail": "wali@example.com"
}
```

- **Response `201`:** objek pendaftaran. Header `Location: /api/v1/admissions?id=<admission-id>`.

```json
{
  "data": {
    "id": "<admission-id>",
    "registrationNumber": "PSB-2026-0001",
    "status": "submitted",
    "submittedAt": "2026-05-10T10:00:00Z"
  }
}
```

- **Validasi proposal:** `fullName` wajib; `gender` bernilai `male` atau `female`; `birthDate` format `YYYY-MM-DD`; `guardianName` dan `guardianPhone` wajib; email berformat valid jika diisi.
- **Aturan:** sekolah harus aktif dan pendaftaran harus dibuka; data tidak boleh masuk ke sekolah lain.
- **Error:** `400`, `404`, `409` duplikat, `429` rate limit.
- **Open:** dokumen, biaya, verifikasi, dan aturan duplikat.

## 3. Daftar Pendaftar

- **Method:** `GET`
- **Path:** `/api/v1/admissions`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `search`, `status`
- **Auth:** Admin Sekolah; Super Admin jika kebijakan mengizinkan.
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<admission-id>",
      "registrationNumber": "PSB-2026-0001",
      "fullName": "Nama Calon Siswa",
      "status": "submitted",
      "submittedAt": "2026-05-10T10:00:00Z"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

- **Aturan:** hanya pendaftar sekolah tersebut yang boleh tampil.
- **Error:** `401`, `403`.

## 4. Detail Pendaftar

- **Method:** `GET`
- **Path:** `/api/v1/admissions`
- **Query wajib:** `id` (ID pendaftaran)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah; Super Admin jika kebijakan mengizinkan.
- **Response `200`:** data pendaftar lengkap, status, catatan keputusan, dan `studentId` jika sudah dikonversi.
- **Error:** `403`, `404`.

## 5. Ubah Data Pendaftar

- **Method:** `PATCH`
- **Path:** `/api/v1/admissions`
- **Query wajib:** `id` (ID pendaftaran)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** field data pendaftar yang diizinkan.
- **Aturan:** perubahan data setelah status `converted` tidak boleh mengubah data siswa secara otomatis.
- **Error:** `400`, `403`, `404`, `409`.
- **Open:** apakah Admin boleh mengubah data pendaftar atau hanya status.

## 6. Keputusan Pendaftaran

- **Method:** `POST`
- **Path:** `/api/v1/admissions/decision`
- **Query wajib:** `id` (ID pendaftaran)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request:**

```json
{
  "decision": "accepted",
  "note": "Memenuhi persyaratan"
}
```

- **Response `200`:** pendaftaran dengan status terbaru.
- **Validasi proposal:** `decision` bernilai `accepted`, `rejected`, atau `waitlisted`; `note` opsional.
- **Aturan:** keputusan tidak boleh diberikan pada pendaftaran `converted`; riwayat keputusan harus tersimpan jika audit diaktifkan.
- **Error:** `400`, `403`, `404`, `409` status tidak valid.
- **Open:** apakah keputusan dapat diubah setelah diberikan.

## 7. Konversi Menjadi Siswa

- **Method:** `POST`
- **Path:** `/api/v1/admissions/convert`
- **Query wajib:** `id` (ID pendaftaran)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** field tambahan data siswa yang belum ada di pendaftaran.
- **Response `201`:**

```json
{
  "data": {
    "admissionId": "<admission-id>",
    "studentId": "<student-id>",
    "status": "converted"
  }
}
```

- **Aturan:** hanya status `accepted` yang boleh dikonversi; konversi hanya boleh terjadi sekali; data siswa mengikuti kontrak Master Siswa.
- **Error:** `400` status tidak memenuhi; `403`; `404`; `409` sudah dikonversi.
- **Open:** field mana yang diisi saat konversi dan bagaimana penanganan NIS/NISN.

## 8. Relasi Data Proposal

```text
School 1 --- N Admission
Admission 0..1 --- 1 Student (setelah konversi)
```

- `Admission` menyimpan data pendaftar dan status.
- `Student` dibuat saat konversi dan ditautkan melalui `studentId`.
- Data pendaftar tidak boleh terlihat oleh sekolah lain.

## Pertanyaan Terbuka

1. Apakah pendaftar perlu akun untuk memeriksa status?
2. Bagaimana nomor pendaftaran dibuat dan diverifikasi?
3. Apakah ada periode pendaftaran?
4. Apakah ada biaya, dokumen, dan verifikasi?
5. Apa kriteria seleksi dan apakah keputusan dapat diubah?
6. Apakah kuota/jalur penerimaan perlu didukung?
7. Bagaimana penanganan pendaftar ganda?
8. Apakah Super Admin boleh melihat data pendaftar?
