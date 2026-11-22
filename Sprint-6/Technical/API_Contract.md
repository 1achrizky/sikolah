# API Contract — Sprint 6: CBT

> **Status:** Proposal — belum disetujui. Jenis soal, penilaian, dan pengawasan masih **Open**.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 6

| No | Kelompok | Method | Endpoint | Fungsi | Akses | Status |
|---|---|---|---|---|---|---|
| 1 | Bank Soal | `GET` | `/api/v1/question-banks?schoolId={schoolId}` | Daftar bank soal | Guru / Admin Sekolah | Proposal |
| 2 | Bank Soal | `POST` | `/api/v1/question-banks?schoolId={schoolId}` | Buat bank soal | Guru / Admin Sekolah | Proposal |
| 3 | Bank Soal | `GET` | `/api/v1/question-banks?id={bankId}` | Detail bank soal | Guru pemilik / Admin Sekolah | Proposal |
| 4 | Bank Soal | `PATCH` | `/api/v1/question-banks?id={bankId}` | Ubah bank soal | Guru pemilik / Admin Sekolah | Proposal |
| 5 | Bank Soal | `DELETE` | `/api/v1/question-banks?id={bankId}` | Hapus bank soal | Guru pemilik / Admin Sekolah | Proposal |
| 6 | Soal | `GET` | `/api/v1/questions?bankId={bankId}` | Daftar soal | Guru / Admin Sekolah | Proposal |
| 7 | Soal | `POST` | `/api/v1/questions?bankId={bankId}` | Tambah soal | Guru / Admin Sekolah | Proposal |
| 8 | Soal | `PATCH` | `/api/v1/questions?id={questionId}` | Ubah soal | Guru / Admin Sekolah | Proposal |
| 9 | Soal | `DELETE` | `/api/v1/questions?id={questionId}` | Hapus soal | Guru / Admin Sekolah | Proposal |
| 10 | Ujian | `GET` | `/api/v1/exams?schoolId={schoolId}` | Daftar ujian | Guru / Admin Sekolah / Siswa (ditugaskan) | Proposal |
| 11 | Ujian | `POST` | `/api/v1/exams?schoolId={schoolId}` | Buat ujian | Guru / Admin Sekolah | **Blocked** |
| 12 | Ujian | `GET` | `/api/v1/exams?id={examId}` | Detail ujian | Guru / Admin Sekolah | **Blocked** |
| 13 | Ujian | `PATCH` | `/api/v1/exams?id={examId}` | Ubah ujian | Guru / Admin Sekolah | **Blocked** |
| 14 | Ujian | `POST` | `/api/v1/exams/publish?id={examId}` | Publikasikan ujian | Guru / Admin Sekolah | **Blocked** |
| 15 | Pelaksanaan | `POST` | `/api/v1/attempts?examId={examId}` | Mulai percobaan | Siswa yang ditugaskan | Proposal |
| 16 | Pelaksanaan | `PATCH` | `/api/v1/attempts/answers?id={attemptId}` | Simpan jawaban | Siswa pemilik percobaan | Proposal |
| 17 | Pelaksanaan | `POST` | `/api/v1/attempts/submit?id={attemptId}` | Kumpulkan ujian | Siswa pemilik percobaan | Proposal |
| 18 | Hasil | `GET` | `/api/v1/exams/results?examId={examId}` | Hasil ujian | Guru / Admin Sekolah / Siswa sendiri (jika diizinkan) | Proposal |

**Catatan:**
- Status **Blocked** berarti endpoint ujian belum dapat difinalkan karena master kelas/mapel/tahun ajaran belum ada.
- Endpoint bank soal, soal, pelaksanaan, dan hasil berstatus **Proposal**.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 6.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list dan create.
- Parent scope resource anak dikirim sebagai query, misalnya `bankId`, `examId`, dan `attemptId`.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/hapus, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404`.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Segmen aksi `publish`, `answers`, `submit`, dan `results` bersifat statis.
- Semua endpoint wajib memeriksa keanggotaan sekolah.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- Kunci jawaban tidak boleh dikirim ke endpoint siswa sebelum ujian dikumpulkan.
- Status ujian proposal: `draft`, `published`, `closed`.
- Status percobaan proposal: `in_progress`, `submitted`, `graded`.

---

## 1. Bank Soal

### 1.1 Daftar Bank Soal

- **Method:** `GET`
- **Path:** `/api/v1/question-banks`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `search`
- **Auth:** Guru/Admin Sekolah.
- **Response `200`:** list bank soal dengan `id`, `name`, `description`, `questionCount`.

### 1.2 Buat Bank Soal

- **Method:** `POST`
- **Path:** `/api/v1/question-banks`
- **Query wajib:** `schoolId`
- **Auth:** Guru/Admin Sekolah.
- **Request proposal:**

```json
{ "name": "Matematika Kelas X", "description": "Bank soal semester ganjil" }
```

- **Response `201`:** objek bank soal. Header `Location: /api/v1/question-banks?id=<bank-id>`.
- **Validasi:** `name` wajib; nama unik per sekolah jika disetujui.
- **Error:** `400`, `403`, `409`.

### 1.3 Detail, Ubah, Hapus Bank Soal

- **Method:** `GET`, `PATCH`, `DELETE`
- **Path:** `/api/v1/question-banks`
- **Query wajib:** `id` (ID bank soal)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Guru pemilik atau Admin Sekolah.
- **Aturan proposal:** bank soal yang sudah dipakai ujian tidak boleh dihapus permanen.
- **Error:** `400`, `403`, `404`, `409`.

## 2. Soal

### 2.1 Daftar Soal

- **Method:** `GET`
- **Path:** `/api/v1/questions`
- **Query wajib:** `bankId`
- **Auth:** Guru/Admin Sekolah.
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<question-id>",
      "type": "multiple_choice",
      "text": "Pertanyaan",
      "score": 10,
      "options": [
        { "key": "A", "text": "Pilihan A", "isCorrect": true },
        { "key": "B", "text": "Pilihan B", "isCorrect": false }
      ]
    }
  ]
}
```

**Catatan:** endpoint ini untuk pembuat soal dan boleh memuat kunci jawaban. Endpoint siswa tidak boleh memuat kunci.

### 2.2 Tambah Soal

- **Method:** `POST`
- **Path:** `/api/v1/questions`
- **Query wajib:** `bankId`
- **Auth:** Guru/Admin Sekolah.
- **Request proposal:**

```json
{
  "type": "multiple_choice",
  "text": "Pertanyaan",
  "score": 10,
  "options": [
    { "key": "A", "text": "Pilihan A", "isCorrect": true },
    { "key": "B", "text": "Pilihan B", "isCorrect": false }
  ]
}
```

- **Response `201`:** objek soal. Header `Location: /api/v1/questions?id=<question-id>`.
- **Validasi proposal:** `text` wajib; `score` lebih dari nol; pilihan ganda memiliki minimal dua opsi dan tepat satu jawaban benar; tipe `essay` tidak memiliki opsi.
- **Error:** `400`, `403`, `404`.
- **Open:** jenis soal final, aturan bobot, dan validasi esai.

### 2.3 Ubah/Hapus Soal

- **Method:** `PATCH`, `DELETE`
- **Path:** `/api/v1/questions`
- **Query wajib:** `id` (ID soal)
- **Query opsional:** `bankId` (validasi silang)
- **Auth:** Guru/Admin Sekolah.
- **Aturan:** soal yang sudah dipakai ujian aktif tidak boleh diubah strukturnya tanpa aturan versi.
- **Open:** versioning soal.

## 3. Ujian

### 3.1 Daftar Ujian

- **Method:** `GET`
- **Path:** `/api/v1/exams`
- **Query wajib:** `schoolId`
- **Query opsional:** `status`, `classId`, `subjectId`, `page`, `per_page`
- **Auth:** Guru/Admin Sekolah; Siswa melihat ujian yang ditugaskan.
- **Response `200`:** list ujian.

### 3.2 Buat Ujian

- **Method:** `POST`
- **Path:** `/api/v1/exams`
- **Query wajib:** `schoolId`
- **Auth:** Guru/Admin Sekolah.
- **Request proposal:**

```json
{
  "title": "Ujian Tengah Semester",
  "questionBankId": "<bank-id>",
  "classId": "<class-id>",
  "subjectId": "<subject-id>",
  "startAt": "2026-09-10T08:00:00+07:00",
  "endAt": "2026-09-10T09:30:00+07:00",
  "durationMinutes": 90,
  "randomizeQuestions": false
}
```

- **Response `201`:** objek ujian dengan status `draft`. Header `Location: /api/v1/exams?id=<exam-id>`.
- **Validasi proposal:** `title` wajib; bank soal valid; `startAt` sebelum `endAt`; durasi lebih dari nol; kelas/mapel valid jika diisi.
- **Error:** `400`, `403`, `404`.
- **Blocked:** `classId`/`subjectId` bergantung pada master yang belum ada.

### 3.3 Detail dan Ubah Ujian

- **Method:** `GET`, `PATCH`
- **Path:** `/api/v1/exams`
- **Query wajib:** `id` (ID ujian)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Guru/Admin Sekolah.
- **Aturan:** ujian `published` hanya boleh diubah pada field terbatas; perubahan soal setelah ujian dimulai tidak diizinkan.
- **Blocked:** Kelas/mapel belum ada.

### 3.4 Publikasikan Ujian

- **Method:** `POST`
- **Path:** `/api/v1/exams/publish`
- **Query wajib:** `id` (ID ujian)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Guru/Admin Sekolah.
- **Response `200`:** ujian dengan status `published`.
- **Validasi:** bank soal memiliki soal; jadwal valid; kelas/siswa tujuan tersedia.
- **Error:** `400`, `403`, `404`, `409`.
- **Blocked:** Kelas/mapel dan status ujian belum final.

## 4. Pelaksanaan Ujian

### 4.1 Mulai Percobaan

- **Method:** `POST`
- **Path:** `/api/v1/attempts`
- **Query wajib:** `examId`
- **Auth:** Siswa yang ditugaskan.
- **Response `201`:**

```json
{
  "data": {
    "attemptId": "<attempt-id>",
    "examId": "<exam-id>",
    "startedAt": "2026-09-10T08:00:00+07:00",
    "expiresAt": "2026-09-10T09:30:00+07:00",
    "questions": [
      {
        "id": "<question-id>",
        "type": "multiple_choice",
        "text": "Pertanyaan",
        "options": [
          { "key": "A", "text": "Pilihan A" },
          { "key": "B", "text": "Pilihan B" }
        ]
      }
    ]
  }
}
```

- **Aturan:** tidak ada `isCorrect` pada respons siswa; siswa hanya dapat memulai dalam periode ujian; percobaan ganda ditolak kecuali diizinkan.
- **Error:** `400`, `403`, `404`, `409`.
- **Open:** pengacakan soal/opsi, aturan percobaan ulang, dan penanganan koneksi terputus.

### 4.2 Simpan Jawaban

- **Method:** `PATCH`
- **Path:** `/api/v1/attempts/answers`
- **Query wajib:** `id` (ID percobaan)
- **Auth:** Siswa pemilik percobaan.
- **Request proposal:**

```json
{
  "answers": [
    { "questionId": "<question-id>", "selectedOptionKey": "A" },
    { "questionId": "<question-id-2>", "answerText": "Jawaban esai" }
  ]
}
```

- **Response `200`:** status simpan.
- **Validasi:** percobaan masih `in_progress`; soal milik ujian; tipe jawaban sesuai tipe soal.
- **Aturan:** simpan dapat dilakukan berulang; jawaban terakhir menggantikan jawaban sebelumnya.
- **Error:** `400`, `403`, `404`, `409` waktu habis.

### 4.3 Kumpulkan Ujian

- **Method:** `POST`
- **Path:** `/api/v1/attempts/submit`
- **Query wajib:** `id` (ID percobaan)
- **Auth:** Siswa pemilik percobaan.
- **Response `200`:** percobaan dengan status `submitted`/`graded`.
- **Aturan:** setelah submit, jawaban tidak dapat diubah; penilaian pilihan ganda dihitung otomatis jika disetujui.
- **Error:** `400`, `403`, `404`, `409` sudah dikumpulkan.

## 5. Hasil Ujian

- **Method:** `GET`
- **Path:** `/api/v1/exams/results`
- **Query wajib:** `examId`
- **Auth:** Guru/Admin Sekolah; Siswa melihat hasil sendiri jika diizinkan.
- **Response `200`:**

```json
{
  "data": [
    {
      "studentId": "<student-id>",
      "attemptId": "<attempt-id>",
      "status": "graded",
      "score": 85,
      "submittedAt": "2026-09-10T09:20:00+07:00"
    }
  ]
}
```

- **Aturan:** hasil siswa lain tidak boleh terlihat oleh siswa; hasil hanya tampil setelah dipublikasikan jika aturan ini disetujui.
- **Error:** `403`, `404`.
- **Open:** publikasi hasil, penilaian esai, dan pembulatan nilai.

## 6. Relasi Data Proposal

```text
School 1 --- N QuestionBank
QuestionBank 1 --- N Question
Exam N --- 1 QuestionBank
Exam 1 --- N Attempt
Student 1 --- N Attempt
Attempt 1 --- N Answer
```

- `Attempt` terhubung ke siswa dan ujian.
- `Answer` terhubung ke soal.
- Kunci jawaban hanya tersedia pada konteks pembuat soal/penilaian.

## Pertanyaan Terbuka

1. Jenis soal dan aturan bobot?
2. Apakah ujian terikat jadwal/mapel?
3. Percobaan ulang dan pengacakan?
4. Pengawasan dan penanganan koneksi terputus?
5. Penilaian esai dan publikasi hasil?
6. Apakah bank soal dapat dibagi antar-guru?
7. Apakah soal memiliki versi?
8. Kapan hasil boleh dilihat siswa?
