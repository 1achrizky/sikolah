# API Contract — Sprint 2: Master Data Siswa dan Guru

> **Status:** Proposal — belum disetujui. Field dan aturan di bawah adalah usulan minimum. Daftar field final masih **Open**.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 2

| No | Kelompok | Method | Endpoint | Fungsi | Akses |
|---|---|---|---|---|---|
| 1 | Siswa | `GET` | `/api/v1/students?schoolId={schoolId}` | Daftar siswa | Admin Sekolah / Guru (lihat) |
| 2 | Siswa | `POST` | `/api/v1/students?schoolId={schoolId}` | Tambah siswa | Admin Sekolah |
| 3 | Siswa | `GET` | `/api/v1/students?id={studentId}` | Detail siswa | Admin Sekolah / Guru (lihat) |
| 4 | Siswa | `PATCH` | `/api/v1/students?id={studentId}` | Ubah siswa | Admin Sekolah |
| 5 | Siswa | `DELETE` | `/api/v1/students?id={studentId}` | Nonaktifkan siswa | Admin Sekolah |
| 6 | Guru | `GET` | `/api/v1/teachers?schoolId={schoolId}` | Daftar guru | Admin Sekolah / Guru (lihat) |
| 7 | Guru | `POST` | `/api/v1/teachers?schoolId={schoolId}` | Tambah guru | Admin Sekolah |
| 8 | Guru | `GET` | `/api/v1/teachers?id={teacherId}` | Detail guru | Admin Sekolah / Guru (lihat) |
| 9 | Guru | `PATCH` | `/api/v1/teachers?id={teacherId}` | Ubah guru | Admin Sekolah |
| 10 | Guru | `DELETE` | `/api/v1/teachers?id={teacherId}` | Nonaktifkan guru | Admin Sekolah |

**Catatan:**
- Seluruh endpoint pada tabel di atas masih berstatus **Proposal**.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 2.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list dan create.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/nonaktifkan, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna pada sekolah tersebut. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404` agar tidak membocorkan keberadaan data.
- Semua endpoint sekolah wajib memeriksa keanggotaan pengguna pada sekolah pemilik data.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- Penghapusan proposal menggunakan nonaktifkan (`status = inactive`), bukan hard delete.
- NIS, NISN, dan NIP adalah **field proposal** dan belum disetujui.

---

## 1. Daftar Siswa

- **Method:** `GET`
- **Path:** `/api/v1/students`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `search`, `status`, `gender`
- **Auth:** Auth; Admin Sekolah atau Guru (lihat saja, proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<student-id>",
      "fullName": "Nama Siswa",
      "nis": "001234",
      "nisn": "0012345678",
      "gender": "male",
      "birthDate": "2010-01-31",
      "status": "active",
      "userId": null
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

- **Aturan:** `schoolId` wajib dan pengguna harus anggota sekolah tersebut. `search` mencocokkan nama/NIS/NISN. Data sekolah lain tidak boleh muncul.
- **Error:** `400` query tidak valid, `401`, `403`.
- **Open:** field yang dapat dicari dan diurutkan.

## 2. Tambah Siswa

- **Method:** `POST`
- **Path:** `/api/v1/students`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "fullName": "Nama Siswa",
  "nis": "001234",
  "nisn": "0012345678",
  "gender": "male",
  "birthDate": "2010-01-31",
  "status": "active",
  "userId": null
}
```

- **Response `201`:** objek siswa yang dibuat. Header `Location: /api/v1/students?id=<student-id>`.
- **Validasi proposal:** `schoolId` wajib dan pengguna harus anggota sekolah; `fullName` wajib; `nis` dan `nisn` unik per sekolah jika diisi; `gender` bernilai `male` atau `female`; `birthDate` berformat `YYYY-MM-DD`; `status` bernilai `active` atau `inactive`; `userId` jika diisi harus pengguna sekolah yang sama.
- **Error:** `400`, `403`, `409` duplikat NIS/NISN.
- **Open:** kewajiban NIS/NISN, format tanggal final, dan field tambahan.

## 3. Detail Siswa

- **Method:** `GET`
- **Path:** `/api/v1/students`
- **Query wajib:** `id` (ID siswa)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah atau Guru (lihat saja, proposal).
- **Response `200`:** objek siswa.
- **Aturan:** server memvalidasi keanggotaan pengguna pada sekolah pemilik siswa. Jika `schoolId` dikirim dan tidak cocok dengan data, kembalikan `404`.
- **Error:** `400`, `403`, `404`.

## 4. Ubah Siswa

- **Method:** `PATCH`
- **Path:** `/api/v1/students`
- **Query wajib:** `id` (ID siswa)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** field yang sama dengan tambah siswa.
- **Aturan:** perubahan `userId` harus memvalidasi kepemilikan sekolah dan peran pengguna. `id` dan `schoolId` tidak boleh diubah melalui body.
- **Error:** `400`, `403`, `404`, `409`.

## 5. Nonaktifkan Siswa

- **Method:** `DELETE`
- **Path:** `/api/v1/students`
- **Query wajib:** `id` (ID siswa)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Response:** `204`.
- **Aturan proposal:** mengubah `status` menjadi `inactive`; data tetap dapat dibaca oleh Admin melalui filter.
- **Error:** `400`, `403`, `404`.
- **Open:** apakah siswa yang sudah dirujuk modul lain boleh dinonaktifkan.

## 6. Daftar Guru

- **Method:** `GET`
- **Path:** `/api/v1/teachers`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `search`, `status`, `gender`
- **Auth:** Auth; Admin Sekolah atau Guru (lihat saja, proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<teacher-id>",
      "fullName": "Nama Guru",
      "nip": "198001012005011001",
      "gender": "female",
      "status": "active",
      "userId": "<user-id>"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

- **Aturan:** `schoolId` wajib dan pengguna harus anggota sekolah tersebut.
- **Error:** `400`, `401`, `403`.

## 7. Tambah Guru

- **Method:** `POST`
- **Path:** `/api/v1/teachers`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "fullName": "Nama Guru",
  "nip": "198001012005011001",
  "gender": "female",
  "status": "active",
  "userId": null
}
```

- **Response `201`:** objek guru. Header `Location: /api/v1/teachers?id=<teacher-id>`.
- **Validasi proposal:** `schoolId` wajib dan pengguna harus anggota sekolah; `fullName` wajib; `nip` unik per sekolah jika diisi; `gender` bernilai `male` atau `female`; `status` bernilai `active` atau `inactive`; `userId` harus pengguna sekolah yang sama dengan peran `guru`.
- **Error:** `400`, `403`, `409` duplikat NIP.

## 8. Detail, Ubah, dan Nonaktifkan Guru

### 8.1 Detail Guru

- **Method:** `GET`
- **Path:** `/api/v1/teachers`
- **Query wajib:** `id` (ID guru)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah atau Guru (lihat saja, proposal).
- **Aturan:** sama dengan detail siswa; ketidakcocokan `schoolId` dikembalikan `404`.

### 8.2 Ubah Guru

- **Method:** `PATCH`
- **Path:** `/api/v1/teachers`
- **Query wajib:** `id` (ID guru)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** field yang sama dengan tambah guru.

### 8.3 Nonaktifkan Guru

- **Method:** `DELETE`
- **Path:** `/api/v1/teachers`
- **Query wajib:** `id` (ID guru)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Response:** `204`.

- **Error untuk 8.1–8.3:** `400`, `403`, `404`, `409`.

## 9. Relasi Data Proposal

```text
School 1 --- N Student
School 1 --- N Teacher
User 0..1 --- 1 Student (proposal)
User 0..1 --- 1 Teacher (proposal)
```

- Relasi siswa/guru ke akun pengguna belum disetujui.
- Relasi wali siswa ke siswa belum digambarkan karena aturannya belum ada.

## Pertanyaan Terbuka

1. Apa field final siswa dan guru?
2. Apakah NIS/NISN/NIP wajib dan unik per sekolah?
3. Apakah data siswa harus terhubung ke kelas/rombel?
4. Apakah data guru harus terhubung ke mata pelajaran?
5. Apakah satu akun dapat ditautkan ke lebih dari satu data siswa/guru?
6. Apakah Guru boleh melihat data siswa?
7. Apakah diperlukan impor massal?
8. Apakah nonaktifkan cukup, atau perlu hapus permanen?
