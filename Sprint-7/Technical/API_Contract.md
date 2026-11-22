# API Contract — Sprint 7: eRaport

> **Status:** Proposal — belum disetujui. Komponen nilai, skala, periode, dan format rapor masih **Open**.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 7

| No | Kelompok | Method | Endpoint | Fungsi | Akses | Status |
|---|---|---|---|---|---|---|
| 1 | Nilai | `GET` | `/api/v1/grade-components?schoolId={schoolId}` | Daftar komponen nilai | Guru / Admin Sekolah | Proposal |
| 2 | Nilai | `POST` | `/api/v1/grade-components?schoolId={schoolId}` | Buat komponen nilai | Admin Sekolah | Proposal |
| 3 | Nilai | `PUT` | `/api/v1/grades?schoolId={schoolId}` | Input nilai | Guru pengampu / Admin Sekolah | **Blocked** |
| 4 | Nilai | `GET` | `/api/v1/grades/summary?schoolId={schoolId}` | Rekap nilai | Guru / Admin Sekolah / Siswa / Wali terkait | **Blocked** |
| 5 | Rapor | `POST` | `/api/v1/report-cards/generate?schoolId={schoolId}` | Generate rapor | Admin Sekolah | **Blocked** |
| 6 | Rapor | `GET` | `/api/v1/report-cards?schoolId={schoolId}` | Daftar rapor | Admin Sekolah / Guru wali / Siswa / Wali terkait | Proposal |
| 7 | Rapor | `GET` | `/api/v1/report-cards?id={reportCardId}` | Detail rapor | Admin Sekolah / Siswa / Wali terkait | Proposal |
| 8 | Rapor | `POST` | `/api/v1/report-cards/publish?id={reportCardId}` | Publikasi rapor | Admin Sekolah | Proposal |
| 9 | Rapor | `GET` | `/api/v1/report-cards?studentId={studentId}` | Rapor siswa | Siswa / Wali terkait / Admin Sekolah | Proposal |

**Catatan:**
- Status **Blocked** berarti endpoint yang bergantung pada master kelas/mapel/periode dan kebijakan penilaian belum dapat difinalkan.
- Endpoint komponen nilai, daftar/detail rapor, publikasi, dan rapor siswa berstatus **Proposal**.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 7.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list, create, dan aksi.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/publikasi, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404`.
- Rapor siswa difilter melalui query `studentId` pada resource `report-cards`.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Segmen aksi `summary`, `generate`, dan `publish` bersifat statis.
- Semua endpoint wajib memeriksa keanggotaan sekolah.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- `classId`, `subjectId`, dan `term` adalah **field proposal** yang bergantung pada master data belum ada.
- Skala nilai proposal: 0–100.
- Status rapor proposal: `draft`, `published`.

---

## 1. Komponen Nilai

### 1.1 Daftar Komponen

- **Method:** `GET`
- **Path:** `/api/v1/grade-components`
- **Query wajib:** `schoolId`
- **Auth:** Guru/Admin Sekolah.
- **Response `200`:**

```json
{
  "data": [
    { "id": "<component-id>", "name": "Tugas", "weight": 20 },
    { "id": "<component-id-2>", "name": "UTS", "weight": 30 }
  ]
}
```

### 1.2 Buat Komponen

- **Method:** `POST`
- **Path:** `/api/v1/grade-components`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{ "name": "Tugas", "weight": 20 }
```

- **Validasi proposal:** `name` wajib; `weight` lebih dari nol; total bobot per periode harus 100 jika aturan ini disetujui.
- **Error:** `400`, `403`, `409`.
- **Open:** apakah komponen bersifat global sekolah atau per mapel/periode.

## 2. Input Nilai

- **Method:** `PUT`
- **Path:** `/api/v1/grades`
- **Query wajib:** `schoolId`
- **Auth:** Guru pengampu atau Admin Sekolah.
- **Request proposal:**

```json
{
  "classId": "<class-id>",
  "subjectId": "<subject-id>",
  "term": "2026-1",
  "grades": [
    {
      "studentId": "<student-id>",
      "componentId": "<component-id>",
      "score": 85,
      "note": null
    }
  ]
}
```

- **Response `200`:** daftar nilai tersimpan.
- **Validasi proposal:** siswa terdaftar pada kelas; `score` antara 0 dan 100; komponen valid; guru berwenang pada mapel/kelas.
- **Aturan:** input dapat diulang; nilai terakhir menggantikan nilai sebelumnya selama rapor belum dipublikasikan.
- **Error:** `400`, `403`, `404`, `409` rapor sudah published.
- **Blocked:** Kelas, mapel, dan periode belum ada.
- **Open:** apakah input per komponen atau nilai akhir langsung.

## 3. Rekap Nilai

- **Method:** `GET`
- **Path:** `/api/v1/grades/summary`
- **Query wajib:** `schoolId`
- **Query opsional:** `classId`, `subjectId`, `term`, `studentId`
- **Auth:** Guru/Admin Sekolah; Siswa/Wali terkait (lihat proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "studentId": "<student-id>",
      "studentName": "Nama Siswa",
      "subjectId": "<subject-id>",
      "term": "2026-1",
      "components": [
        { "componentId": "<component-id>", "name": "Tugas", "score": 85, "weight": 20 }
      ],
      "finalScore": 84.5,
      "isComplete": true
    }
  ]
}
```

- **Aturan:** `finalScore` dihitung sesuai bobot yang disetujui; siswa/wali hanya melihat data terkait.
- **Error:** `400`, `403`.
- **Blocked:** Kelas, mapel, dan periode belum ada.
- **Open:** formula pembulatan dan bobot.

## 4. Generate Rapor

- **Method:** `POST`
- **Path:** `/api/v1/report-cards/generate`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "classId": "<class-id>",
  "term": "2026-1",
  "studentIds": ["<student-id>"]
}
```

- **Response `201`:**

```json
{
  "data": [
    {
      "id": "<report-card-id>",
      "studentId": "<student-id>",
      "term": "2026-1",
      "status": "draft",
      "generatedAt": "2026-12-20T10:00:00Z"
    }
  ]
}
```

- **Validasi proposal:** nilai wajib lengkap; `studentIds` harus siswa pada kelas tersebut; rapor belum pernah dibuat untuk periode yang sama atau aturan regenerate disetujui.
- **Aturan:** rapor menyimpan snapshot nilai saat dibuat.
- **Error:** `400` nilai belum lengkap; `403`; `404`; `409` rapor sudah ada/published.
- **Open:** apakah generate per siswa atau per kelas; apakah nilai kurang boleh dianggap nol.
- **Blocked:** Kelas, mapel, dan periode belum ada.

## 5. Daftar dan Detail Rapor

### 5.1 Daftar Rapor

- **Method:** `GET`
- **Path:** `/api/v1/report-cards`
- **Query wajib:** `schoolId`
- **Query opsional:** `classId`, `term`, `status`, `studentId`, `page`, `per_page`
- **Auth:** Admin Sekolah; Guru wali (jika ada); Siswa/Wali terkait (lihat proposal).
- **Response `200`:** list rapor ringkas.

### 5.2 Detail Rapor

- **Method:** `GET`
- **Path:** `/api/v1/report-cards`
- **Query wajib:** `id` (ID rapor)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah; Siswa/Wali terkait.
- **Response `200`:** rapor dengan nilai per mapel, status, dan waktu publikasi.
- **Aturan:** siswa/wali hanya dapat membuka rapor terkait dan yang sudah `published` (kecuali admin).
- **Error:** `403`, `404`.

## 6. Publikasi Rapor

- **Method:** `POST`
- **Path:** `/api/v1/report-cards/publish`
- **Query wajib:** `id` (ID rapor)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Response `200`:** rapor dengan status `published`.
- **Aturan:** rapor harus berstatus `draft` dan lengkap; publikasi mencatat waktu dan pelaku jika audit diaktifkan.
- **Error:** `400`, `403`, `404`, `409`.
- **Open:** apakah publikasi dapat dibatalkan; apakah rapor published dapat direvisi.

## 7. Rapor Siswa

- **Method:** `GET`
- **Path:** `/api/v1/report-cards`
- **Query wajib:** `studentId`
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Siswa/Wali terkait; Admin Sekolah.
- **Response `200`:** daftar rapor siswa yang sudah dipublikasikan.
- **Aturan:** akses hanya untuk siswa terkait; rapor draft tidak ditampilkan ke siswa/wali.
- **Error:** `403`, `404`.

## 8. Relasi Data Proposal

```text
School 1 --- N GradeComponent
Student 1 --- N Grade
Grade N --- 1 GradeComponent
ReportCard 1 --- N ReportCardLine (snapshot nilai)
Student 1 --- N ReportCard
```

- `ReportCardLine` menyimpan snapshot nilai saat rapor dibuat.
- Perubahan nilai setelah publikasi tidak mengubah rapor lama kecuali mekanisme revisi disetujui.

## Pertanyaan Terbuka

1. Komponen nilai dan bobotnya?
2. Apakah komponen per sekolah, per mapel, atau per periode?
3. Skala nilai dan pembulatan?
4. Apakah nilai CBT otomatis masuk?
5. Siapa yang boleh input/ubah nilai?
6. Apakah rapor perlu PDF/cetak?
7. Apakah rapor published boleh direvisi?
8. Apakah peringkat diperlukan?
9. Bagaimana struktur mapel, kelas, dan semester?
