# API Contract — Sprint 8: Assets

> **Status:** Proposal — belum disetujui. Model penugasan, lokasi, nilai aset, dan perawatan masih **Open**.
>
> **Base path proposal:** `/api/v1`
> **Konvensi URL proposal:** identifier dikirim melalui query parameter. Path tidak memakai path parameter. Lihat [`../../go-convention.instruction.md`](../../go-convention.instruction.md).
> **Autentikasi:** mengikuti kontrak Sprint 1.

## Ringkasan Endpoint Sprint 8

| No | Kelompok | Method | Endpoint | Fungsi | Akses |
|---|---|---|---|---|---|
| 1 | Kategori | `GET` | `/api/v1/asset-categories?schoolId={schoolId}` | Daftar kategori aset | Admin Sekolah / Guru (lihat) |
| 2 | Kategori | `POST` | `/api/v1/asset-categories?schoolId={schoolId}` | Buat kategori aset | Admin Sekolah |
| 3 | Kategori | `PATCH` | `/api/v1/asset-categories?id={categoryId}` | Ubah kategori aset | Admin Sekolah |
| 4 | Kategori | `DELETE` | `/api/v1/asset-categories?id={categoryId}` | Hapus kategori aset | Admin Sekolah |
| 5 | Aset | `GET` | `/api/v1/assets?schoolId={schoolId}` | Daftar aset | Admin Sekolah / Guru (lihat aset terkait) |
| 6 | Aset | `POST` | `/api/v1/assets?schoolId={schoolId}` | Tambah aset | Admin Sekolah |
| 7 | Aset | `GET` | `/api/v1/assets?id={assetId}` | Detail aset | Admin Sekolah / Guru terkait |
| 8 | Aset | `PATCH` | `/api/v1/assets?id={assetId}` | Ubah aset | Admin Sekolah |
| 9 | Aset | `DELETE` | `/api/v1/assets?id={assetId}` | Hentikan aset | Admin Sekolah |
| 10 | Penugasan | `POST` | `/api/v1/assets/assignments?assetId={assetId}` | Tugaskan aset | Admin Sekolah |
| 11 | Pengembalian | `POST` | `/api/v1/assets/returns?assetId={assetId}` | Kembalikan aset | Admin Sekolah |
| 12 | Riwayat | `GET` | `/api/v1/assets/history?assetId={assetId}` | Riwayat aset | Admin Sekolah |

**Catatan:**
- Seluruh endpoint pada tabel di atas masih berstatus **Proposal**.
- Endpoint di luar tabel ini tidak termasuk cakupan Sprint 8.
- Query parameter di luar yang didokumentasikan pada tiap endpoint ditolak `400`.
- Detail request, response, validasi, error, dan aturan bisnis dijelaskan pada bagian per endpoint di bawah.

## Konvensi Umum

- Identifier resource tunggal dikirim sebagai query `id`, bukan path parameter.
- Scope sekolah dikirim sebagai query `schoolId` pada operasi list dan create.
- `GET` list dan detail memakai path yang sama; kehadiran query `id` menentukan mode detail, sedangkan tanpa `id` berarti list.
- Pada operasi detail/ubah/hentikan, server menurunkan sekolah dari resource `id` dan wajib memvalidasi keanggotaan pengguna. Jika `schoolId` ikut dikirim, nilainya harus cocok; ketidakcocokan dikembalikan `404`.
- Penugasan, pengembalian, dan riwayat memakai query `assetId` sebagai parent scope.
- Hanya query parameter yang terdokumentasi yang diproses. Query tak dikenal ditolak `400`.
- `per_page` default 20 dan maksimum 100.
- Segmen aksi `assignments`, `returns`, dan `history` bersifat statis.
- Semua endpoint wajib memeriksa keanggotaan sekolah.
- Format error dan list mengikuti [`../../Sprint-1/Technical/API_Contract.md`](../../Sprint-1/Technical/API_Contract.md).
- Status aset proposal: `available`, `assigned`, `retired`.
- Kondisi aset proposal: `good`, `minor_damage`, `major_damage`, `lost`.

---

## 1. Kategori Aset

### 1.1 Daftar Kategori

- **Method:** `GET`
- **Path:** `/api/v1/asset-categories`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah; Guru (lihat saja, proposal).
- **Response `200`:**

```json
{
  "data": [
    { "id": "<category-id>", "name": "Elektronik", "description": "Perangkat elektronik" }
  ]
}
```

### 1.2 Buat Kategori

- **Method:** `POST`
- **Path:** `/api/v1/asset-categories`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{ "name": "Elektronik", "description": "Perangkat elektronik" }
```

- **Response `201`:** objek kategori. Header `Location: /api/v1/asset-categories?id=<category-id>`.
- **Validasi:** `name` wajib dan unik per sekolah.
- **Error:** `400`, `403`, `409` duplikat.

### 1.3 Ubah/Hapus Kategori

- **Method:** `PATCH`, `DELETE`
- **Path:** `/api/v1/asset-categories`
- **Query wajib:** `id` (ID kategori)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Aturan:** kategori yang masih dipakai aset tidak boleh dihapus.
- **Error:** `400`, `403`, `404`, `409`.

## 2. Daftar Aset

- **Method:** `GET`
- **Path:** `/api/v1/assets`
- **Query wajib:** `schoolId`
- **Query opsional:** `page`, `per_page`, `search`, `categoryId`, `status`, `condition`
- **Auth:** Admin Sekolah; Guru (lihat aset terkait, proposal).
- **Response `200`:**

```json
{
  "data": [
    {
      "id": "<asset-id>",
      "assetCode": "AST-0001",
      "name": "Laptop",
      "categoryId": "<category-id>",
      "status": "assigned",
      "condition": "good",
      "assignedToUserId": "<user-id>"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 1 }
}
```

- **Aturan:** hanya aset sekolah tersebut yang boleh tampil.
- **Error:** `401`, `403`.

## 3. Tambah Aset

- **Method:** `POST`
- **Path:** `/api/v1/assets`
- **Query wajib:** `schoolId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "assetCode": "AST-0001",
  "name": "Laptop",
  "categoryId": "<category-id>",
  "acquisitionDate": "2026-01-10",
  "acquisitionValue": 8000000,
  "location": "Ruang Guru",
  "condition": "good",
  "note": null
}
```

- **Response `201`:** objek aset dengan status `available`. Header `Location: /api/v1/assets?id=<asset-id>`.
- **Validasi proposal:** `assetCode` dan `name` wajib; `assetCode` unik per sekolah; `categoryId` valid; `condition` sesuai enum; `acquisitionValue` tidak negatif jika diisi.
- **Error:** `400`, `403`, `404`, `409` kode aset duplikat.
- **Open:** apakah nilai perolehan dan lokasi diperlukan.

## 4. Detail dan Ubah Aset

### 4.1 Detail Aset

- **Method:** `GET`
- **Path:** `/api/v1/assets`
- **Query wajib:** `id` (ID aset)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah; Guru terkait (proposal).

### 4.2 Ubah Aset

- **Method:** `PATCH`
- **Path:** `/api/v1/assets`
- **Query wajib:** `id` (ID aset)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Request proposal:** `name`, `categoryId`, `acquisitionDate`, `acquisitionValue`, `location`, `condition`, `note`.
- **Aturan:** `assetCode` tidak dapat diubah setelah dibuat kecuali disetujui; aset `retired` tidak dapat diaktifkan kembali tanpa aturan khusus.
- **Error:** `400`, `403`, `404`, `409`.

### 4.3 Hentikan Aset

- **Method:** `DELETE`
- **Path:** `/api/v1/assets`
- **Query wajib:** `id` (ID aset)
- **Query opsional:** `schoolId` (validasi silang)
- **Auth:** Admin Sekolah.
- **Response:** `204`.
- **Aturan proposal:** status menjadi `retired`; aset tidak dihapus permanen jika memiliki riwayat.
- **Error:** `400` jika masih ditugaskan; `403`; `404`.

## 5. Penugasan Aset

- **Method:** `POST`
- **Path:** `/api/v1/assets/assignments`
- **Query wajib:** `assetId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "assignedToUserId": "<user-id>",
  "assignedAt": "2026-02-01",
  "note": "Dipinjamkan untuk kegiatan belajar"
}
```

- **Response `201`:** objek penugasan dan status aset `assigned`.
- **Validasi proposal:** aset berstatus `available`; pengguna milik sekolah yang sama; tidak ada penugasan aktif lain.
- **Error:** `400`, `403`, `404`, `409` sudah ditugaskan.
- **Open:** penugasan ke lokasi dan riwayat.

## 6. Pengembalian Aset

- **Method:** `POST`
- **Path:** `/api/v1/assets/returns`
- **Query wajib:** `assetId`
- **Auth:** Admin Sekolah.
- **Request proposal:**

```json
{
  "returnedAt": "2026-03-01",
  "condition": "minor_damage",
  "note": "Lecet pada bodi"
}
```

- **Response `200`:** penugasan ditutup dan status aset `available`.
- **Validasi proposal:** aset sedang ditugaskan; `condition` valid.
- **Aturan:** kondisi aset diperbarui dan riwayat dicatat.
- **Error:** `400`, `403`, `404`, `409`.

## 7. Riwayat Aset

- **Method:** `GET`
- **Path:** `/api/v1/assets/history`
- **Query wajib:** `assetId`
- **Auth:** Admin Sekolah.
- **Response `200`:** daftar penugasan dan perubahan kondisi.
- **Aturan:** riwayat tidak boleh dihapus.
- **Error:** `403`, `404`.
- **Open:** retensi dan audit trail.

## 8. Relasi Data Proposal

```text
School 1 --- N AssetCategory
School 1 --- N Asset
Asset N --- 1 AssetCategory
Asset 1 --- N AssetAssignment
User 1 --- N AssetAssignment
Asset 1 --- N AssetConditionHistory
```

- Satu aset hanya memiliki satu penugasan aktif.
- Riwayat penugasan dan kondisi disimpan.
- Relasi lokasi belum digambarkan karena belum diputuskan.

## Pertanyaan Terbuka

1. Aset ditugaskan ke pengguna, lokasi, atau keduanya?
2. Apakah master lokasi/ruang diperlukan?
3. Apakah nilai perolehan dan penyusutan diperlukan?
4. Apakah perawatan/servis dicatat?
5. Apakah pengadaan dan persetujuan diperlukan?
6. Apakah QR/barcode diperlukan?
7. Apakah Guru dapat melihat aset terkait?
8. Apakah aset hilang/rusak berat dihentikan atau dihapus?
9. Apakah foto/dokumen diperlukan?
10. Apakah ekspor laporan diperlukan?
