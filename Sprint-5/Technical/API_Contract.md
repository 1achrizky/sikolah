# API Contract — Sprint 5: SPP

> **Status:** Proposal — belum disetujui. Skema tagihan, metode pembayaran, dan aturan nominal masih **Open**.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 5

| No | Kelompok | Method | Endpoint | Fungsi | Akses |
|---|---|---|---|---|---|
| 1 | Tagihan | `GET` | `/api/v1/bills?schoolId={schoolId}` | Daftar tagihan | Admin Sekolah |
| 2 | Tagihan | `POST` | `/api/v1/bills?schoolId={schoolId}` | Buat tagihan | Admin Sekolah |
| 3 | Tagihan | `GET` | `/api/v1/bills?id={billId}` | Detail tagihan | Admin Sekolah / Siswa / Wali terkait |
| 4 | Tagihan | `PATCH` | `/api/v1/bills?id={billId}` | Ubah tagihan | Admin Sekolah |
| 5 | Tagihan | `DELETE` | `/api/v1/bills?id={billId}` | Batalkan tagihan | Admin Sekolah |
| 6 | Pembayaran | `POST` | `/api/v1/payments?billId={billId}` | Catat pembayaran | Admin Sekolah |
| 7 | Pembayaran | `GET` | `/api/v1/payments?billId={billId}` | Riwayat pembayaran | Admin Sekolah / Siswa / Wali terkait |
| 8 | Tagihan | `GET` | `/api/v1/bills?schoolId={schoolId}&studentId={studentId}` | Tagihan siswa | Admin Sekolah / Siswa / Wali terkait |
| 9 | Laporan | `GET` | `/api/v1/bills/arrears?schoolId={schoolId}` | Laporan tunggakan | Admin Sekolah |

**Catatan:**
- Seluruh endpoint pada tabel di atas masih berstatus **Proposal**.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 5.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list dan create.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/batal, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404`.
- Resource pembayaran memakai query `billId` sebagai parent scope; identifier pembayaran tunggal memakai `id` jika dibutuhkan.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Segmen aksi `arrears` bersifat statis.
- Semua endpoint wajib memeriksa keanggotaan sekolah.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- Nominal proposal: bilangan bulat Rupiah tanpa desimal.
- Status tagihan proposal: `unpaid`, `partial`, `paid`, `overdue`, `cancelled`.

---

## 1. Daftar Tagihan

- **Method:** `GET`
- **Path:** `/api/v1/bills`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `studentId`, `status`, `period`, `dueFrom`, `dueTo`
- **Auth:** Admin Sekolah.
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<bill-id>",
      "studentId": "<student-id>",
      "title": "SPP Juli 2026",
      "period": "2026-07",
      "amount": 500000,
      "paidAmount": 200000,
      "dueDate": "2026-07-10",
      "status": "partial"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

- **Aturan:** hanya tagihan sekolah tersebut yang boleh tampil.
- **Error:** `401`, `403`.

## 2. Buat Tagihan

- **Method:** `POST`
- **Path:** `/api/v1/bills`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "studentId": "<student-id>",
  "title": "SPP Juli 2026",
  "period": "2026-07",
  "amount": 500000,
  "dueDate": "2026-07-10"
}
```

- **Response `201`:** objek tagihan dengan `status` awal `unpaid`. Header `Location: /api/v1/bills?id=<bill-id>`.
- **Validasi proposal:** `studentId` wajib dan milik sekolah; `title` wajib; `amount` lebih dari nol; `dueDate` format `YYYY-MM-DD`; `period` opsional dengan format `YYYY-MM`.
- **Aturan:** siswa lintas sekolah ditolak.
- **Error:** `400`, `403`, `404`, `409` duplikat tagihan jika aturan duplikasi ditetapkan.
- **Open:** apakah tagihan boleh duplikat untuk siswa/periode yang sama.

## 3. Detail dan Ubah Tagihan

### 3.1 Detail Tagihan

- **Method:** `GET`
- **Path:** `/api/v1/bills`
- **Query wajib:** `id` (ID tagihan)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah; Siswa/Wali terkait (lihat proposal).
- **Response `200`:** data tagihan dan ringkasan pembayaran.

### 3.2 Ubah Tagihan

- **Method:** `PATCH`
- **Path:** `/api/v1/bills`
- **Query wajib:** `id` (ID tagihan)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** `title`, `period`, `amount`, `dueDate`.
- **Aturan:** nominal tidak boleh lebih kecil dari total pembayaran yang sudah tercatat; tagihan `cancelled` tidak dapat diubah.
- **Error:** `400`, `403`, `404`, `409`.

### 3.3 Batalkan Tagihan

- **Method:** `DELETE`
- **Path:** `/api/v1/bills`
- **Query wajib:** `id` (ID tagihan)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Response:** `204`.
- **Aturan proposal:** status menjadi `cancelled`; pembayaran yang sudah ada tidak dihapus.
- **Error:** `400` jika sudah ada pembayaran; `403`; `404`.
- **Open:** apakah tagihan dengan pembayaran boleh dibatalkan.

## 4. Catat Pembayaran

- **Method:** `POST`
- **Path:** `/api/v1/payments`
- **Query wajib:** `billId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "amount": 200000,
  "paidAt": "2026-07-05",
  "method": "transfer",
  "reference": "TRX-001",
  "note": "Transfer bank"
}
```

- **Response `201`:** objek pembayaran dan status tagihan terbaru.
- **Validasi proposal:** `amount` lebih dari nol dan tidak melebihi sisa tagihan; `paidAt` format `YYYY-MM-DD`; `method` bernilai `cash`, `transfer`, atau `other`.
- **Aturan:** tagihan `cancelled`/`paid` tidak dapat menerima pembayaran baru; status tagihan dihitung ulang setelah pembayaran.
- **Error:** `400`, `403`, `404`, `409`.
- **Open:** pembayaran sebagian, kelebihan bayar, pembatalan pembayaran, dan idempotensi.

## 5. Riwayat Pembayaran

- **Method:** `GET`
- **Path:** `/api/v1/payments`
- **Query wajib:** `billId`
- **Auth:** Admin Sekolah; Siswa/Wali terkait (lihat proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<payment-id>",
      "amount": 200000,
      "paidAt": "2026-07-05",
      "method": "transfer",
      "reference": "TRX-001",
      "recordedBy": "<user-id>"
    }
  ]
}
```

- **Error:** `403`, `404`.

## 6. Tagihan Siswa

- **Method:** `GET`
- **Path:** `/api/v1/bills`
- **Query wajib:** `schoolId`, `studentId`
- **Query opsional:** `status`, `period`, `page`, `per_page`
- **Auth:** Admin Sekolah; Siswa/Wali terkait.
- **Response `200`:** daftar tagihan siswa beserta ringkasan total dan sisa.
- **Aturan:** Siswa/Wali hanya dapat mengakses siswa yang terkait dengannya.
- **Error:** `403`, `404`.

## 7. Laporan Tunggakan

- **Method:** `GET`
- **Path:** `/api/v1/bills/arrears`
- **Query wajib:** `schoolId`
- **Query opsional:** `period`, `dueTo`, `classId`
- **Auth:** Admin Sekolah.
- **Response `200`:**

```json
{
  "data": [
    {
      "studentId": "<student-id>",
      "studentName": "Nama Siswa",
      "outstanding": 300000,
      "billCount": 1
    }
  ],
  "meta": { "totalOutstanding": 300000 }
}
```

- **Aturan:** `outstanding` adalah jumlah `amount - paidAmount` untuk tagihan yang belum lunas dan tidak dibatalkan.
- **Error:** `400`, `403`.
- **Open:** filter kelas bergantung pada master kelas yang belum ada.

## 8. Relasi Data Proposal

```text
School 1 --- N Bill
Student 1 --- N Bill
Bill 1 --- N Payment
```

- `paidAmount` dan `status` dihitung dari pembayaran.
- `Payment` tidak boleh merujuk tagihan sekolah lain.
- Relasi wali ke siswa belum ditetapkan.

## Pertanyaan Terbuka

1. Skema tagihan dan pembuatan otomatis?
2. Payment gateway dan rekonsiliasi?
3. Pembayaran sebagian/kelebihan bayar?
4. Diskon, beasiswa, denda?
5. Kuitansi dan pengingat?
6. Pembatalan pembayaran dan audit trail?
7. Relasi wali ke siswa?
8. Apakah nominal boleh desimal?
