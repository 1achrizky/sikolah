# API Contract — Sprint 3: Jadwal dan Absensi

> **Status:** Proposal — sebagian **Blocked**. Endpoint jadwal bergantung pada master kelas/mapel/tahun ajaran yang belum ada di README.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 3

| No | Kelompok | Method | Endpoint | Fungsi | Akses | Status |
|---|---|---|---|---|---|---|
| 1 | Jadwal | `GET` | `/api/v1/schedules?schoolId={schoolId}` | Daftar jadwal | Admin Sekolah / Guru / Siswa / Wali | **Blocked** |
| 2 | Jadwal | `POST` | `/api/v1/schedules?schoolId={schoolId}` | Tambah jadwal | Admin Sekolah | **Blocked** |
| 3 | Jadwal | `GET` | `/api/v1/schedules?id={scheduleId}` | Detail jadwal | Sesuai hak akses | **Blocked** |
| 4 | Jadwal | `PATCH` | `/api/v1/schedules?id={scheduleId}` | Ubah jadwal | Admin Sekolah | **Blocked** |
| 5 | Jadwal | `DELETE` | `/api/v1/schedules?id={scheduleId}` | Nonaktifkan jadwal | Admin Sekolah | **Blocked** |
| 6 | Kehadiran | `GET` | `/api/v1/attendance?schoolId={schoolId}` | Daftar kehadiran | Admin Sekolah / Guru / Siswa / Wali | Proposal |
| 7 | Kehadiran | `POST` | `/api/v1/attendance?schoolId={schoolId}` | Simpan kehadiran (bulk) | Guru pemilik jadwal / Admin Sekolah | Proposal |
| 8 | Kehadiran | `GET` | `/api/v1/attendance/summary?schoolId={schoolId}` | Rekap kehadiran | Sesuai hak akses | Proposal |
| 9 | Kehadiran | `PATCH` | `/api/v1/attendance?id={attendanceId}` | Koreksi kehadiran | Admin Sekolah / Guru pemilik (jika diizinkan) | Proposal |

**Catatan:**
- Status **Blocked** berarti endpoint belum dapat difinalkan karena master kelas/rombel, mata pelajaran, dan tahun ajaran belum ada.
- Endpoint kehadiran berstatus **Proposal** dan bergantung pada struktur jadwal.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 3.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list dan create.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/nonaktifkan, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna pada sekolah tersebut. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404`.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Segmen aksi seperti `summary` bersifat statis.
- Semua endpoint wajib memeriksa keanggotaan sekolah.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- `classId` dan `subjectId` adalah **field proposal** yang belum memiliki master data.
- Tanggal menggunakan format `YYYY-MM-DD`; waktu menggunakan `HH:mm`.

---

## 1. Daftar Jadwal

- **Method:** `GET`
- **Path:** `/api/v1/schedules`
- **Query wajib:** `schoolId`
- **Query opsional:** `from`, `to`, `classId`, `teacherId`, `type`
- **Auth:** Auth; Admin Sekolah, Guru, Siswa/Wali (proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<schedule-id>",
      "type": "lesson",
      "classId": "<class-id>",
      "subjectId": "<subject-id>",
      "teacherId": "<teacher-id>",
      "dayOfWeek": 1,
      "startTime": "07:00",
      "endTime": "08:30",
      "effectiveFrom": "2026-07-01",
      "effectiveTo": "2026-12-31",
      "status": "active"
    }
  ]
}
```

- **Aturan:** Guru hanya melihat jadwal yang terkait dengannya jika aturan ini disetujui; Siswa/Wali hanya melihat jadwal kelas terkait.
- **Error:** `401`, `403`.
- **Blocked:** Struktur `classId`/`subjectId` belum dapat ditetapkan.

## 2. Tambah Jadwal

- **Method:** `POST`
- **Path:** `/api/v1/schedules`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "type": "lesson",
  "classId": "<class-id>",
  "subjectId": "<subject-id>",
  "teacherId": "<teacher-id>",
  "dayOfWeek": 1,
  "startTime": "07:00",
  "endTime": "08:30",
  "effectiveFrom": "2026-07-01",
  "effectiveTo": "2026-12-31"
}
```

- **Response `201`:** objek jadwal. Header `Location: /api/v1/schedules?id=<schedule-id>`.
- **Validasi proposal:** `type` bernilai `lesson` atau `activity`; `startTime` lebih awal dari `endTime`; `teacherId` milik sekolah; `classId`/`subjectId` valid jika diisi; periode berlaku valid.
- **Aturan:** tolak bentrok guru atau kelas pada hari dan jam yang sama.
- **Error:** `400`, `403`, `409` bentrok jadwal.
- **Blocked:** Master kelas/mapel belum ada.

## 3. Detail, Ubah, dan Nonaktifkan Jadwal

**Blocked:** Struktur kelas/rombel, mata pelajaran, dan tahun ajaran belum ada.

### 3.1 Detail Jadwal

- **Method:** `GET`
- **Path:** `/api/v1/schedules`
- **Query wajib:** `id` (ID jadwal)
- **Auth:** Auth sesuai hak akses.

### 3.2 Ubah Jadwal

- **Method:** `PATCH`
- **Path:** `/api/v1/schedules`
- **Query wajib:** `id` (ID jadwal)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** field yang sama dengan tambah jadwal.
- **Aturan:** perubahan harus melewati pemeriksaan bentrok.

### 3.3 Nonaktifkan Jadwal

- **Method:** `DELETE`
- **Path:** `/api/v1/schedules`
- **Query wajib:** `id` (ID jadwal)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Response:** `204`.
- **Aturan proposal:** nonaktifkan, bukan hapus permanen, agar riwayat absensi tetap valid.

- **Error:** `400`, `403`, `404`, `409`.

## 4. Daftar Kehadiran

- **Method:** `GET`
- **Path:** `/api/v1/attendance`
- **Query wajib:** `schoolId`
- **Query opsional:** `scheduleId`, `date`, `classId`, `studentId`
- **Auth:** Auth; Admin Sekolah, Guru, Siswa/Wali (proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<attendance-id>",
      "scheduleId": "<schedule-id>",
      "date": "2026-09-01",
      "studentId": "<student-id>",
      "status": "present",
      "note": null
    }
  ]
}
```

- **Aturan:** Siswa/Wali hanya dapat membaca data siswa terkait. Guru hanya dapat membaca jadwal miliknya.
- **Error:** `401`, `403`, `404`.

## 5. Simpan Kehadiran (Bulk)

- **Method:** `POST`
- **Path:** `/api/v1/attendance`
- **Query wajib:** `schoolId`
- **Auth:** Guru pemilik jadwal atau Admin Sekolah.
- **Request proposal:**

```json
{
  "scheduleId": "<schedule-id>",
  "date": "2026-09-01",
  "records": [
    { "studentId": "<student-id-1>", "status": "present", "note": null },
    { "studentId": "<student-id-2>", "status": "absent", "note": "Tanpa keterangan" }
  ]
}
```

- **Response `200`:** daftar kehadiran tersimpan.
- **Validasi proposal:** `scheduleId` dan `date` wajib; setiap siswa harus terdaftar pada kelas jadwal; status bernilai `present`, `absent`, `late`, atau `excused`; tidak ada siswa duplikat dalam satu request.
- **Aturan:** satu siswa hanya boleh memiliki satu catatan per jadwal dan tanggal. Simpan ulang harus bersifat idempoten atau mengganti catatan sebelumnya sesuai keputusan.
- **Error:** `400`, `403`, `404`, `409`.
- **Open:** apakah simpan ulang menimpa, menolak, atau membuat revisi.

## 6. Rekap Kehadiran

- **Method:** `GET`
- **Path:** `/api/v1/attendance/summary`
- **Query wajib:** `schoolId`
- **Query opsional:** `studentId`, `classId`, `from`, `to`
- **Auth:** Auth sesuai hak akses.
- **Response `200`:**

```json
{
  "data": {
    "studentId": "<student-id>",
    "period": { "from": "2026-07-01", "to": "2026-09-30" },
    "total": 60,
    "present": 55,
    "absent": 3,
    "late": 1,
    "excused": 1
  }
}
```

- **Aturan:** angka harus konsisten dengan detail kehadiran pada periode yang sama.
- **Error:** `400` periode tidak valid; `403`; `404`.

## 7. Koreksi Kehadiran

- **Method:** `PATCH`
- **Path:** `/api/v1/attendance`
- **Query wajib:** `id` (ID kehadiran)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah; Guru pemilik jadwal jika diizinkan.
- **Request proposal:** `status`, `note`, `reason`.
- **Response `200`:** catatan kehadiran terbaru.
- **Aturan:** koreksi harus menyimpan alasan dan siapa yang mengubah jika audit diaktifkan.
- **Error:** `400`, `403`, `404`.
- **Open:** batas waktu koreksi dan kebutuhan audit trail.

## Pertanyaan Terbuka

1. Bagaimana struktur master kelas/rombel dan mata pelajaran?
2. Apakah jadwal mingguan berulang atau per tanggal?
3. Apakah `classId` merujuk rombel, tingkat, atau kelompok lain?
4. Apakah absensi per sesi, per hari, atau per mata pelajaran?
5. Apakah simpan ulang menimpa data atau membuat revisi?
6. Siapa yang boleh mengoreksi dan sampai kapan?
7. Apakah Siswa/Wali boleh melihat rekap?
8. Apakah hari libur dan jadwal pengganti perlu didukung?
