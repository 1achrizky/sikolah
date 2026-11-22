# Go Backend Convention

Panduan ini adalah aturan wajib untuk semua kode backend Go di workspace ini.
Terapkan aturan ini saat menulis, mengubah, atau me-review kode Go.

Ruang lingkup: struktur modul, gaya penulisan, desain layer, kontrak HTTP
(GET, POST, PUT, PATCH, upsert, DELETE), penamaan query parameter, dan
file upload.

Semua identifier resource dikirim melalui query parameter, bukan path
parameter. Path hanya berisi nama resource dan segmen aksi yang statis.
Tujuannya agar URL pendek, mudah dibaca, dan tidak bersarang terlalu dalam.

Jika sebuah aturan bertentangan dengan konvensi proyek yang sudah ada,
konvensi proyek yang menang. Jangan mengubah kontrak yang sudah disetujui
tanpa persetujuan.

---

## 1. Aturan Penulisan (Writing Rules)

### 1.1 Formatting dan lint
- Selalu jalankan `gofmt` (atau `goimports`) sebelum commit.
- Wajib lolos `go vet ./...` dan `golangci-lint run ./...`.
- Import dikelompokkan: stdlib, lalu pihak ketiga, lalu internal project.
- Tidak boleh ada kode mati, import tidak terpakai, atau `TODO` tanpa tiket.

### 1.2 Naming
- Nama package: huruf kecil, satu kata, tanpa underscore (`user`, `payment`).
- Nama file: `snake_case.go` (`user_handler.go`, `user_repository.go`).
- Exported identifier memakai `PascalCase`, unexported `camelCase`.
- Hindari stutter: `user.User` bukan `user.UserModel`.
- Singkatan konsisten: `ID`, `URL`, `HTTP`, `API`, `DTO`.
- Nama variabel pendek hanya untuk scope sempit (`i`, `r`, `ctx`).
- Nama boolean memakai awalan `is`, `has`, `can`, `should`.

### 1.3 Error handling
- Error adalah nilai; kembalikan, jangan `panic` di jalur request.
- Bungkus error dengan konteks: `fmt.Errorf("get user %s: %w", id, err)`.
- Gunakan sentinel/typed error untuk kondisi yang dipetakan ke HTTP:
  ```go
  var (
      ErrNotFound     = errors.New("resource not found")
      ErrConflict     = errors.New("resource conflict")
      ErrUnauthorized = errors.New("unauthorized")
      ErrForbidden    = errors.New("forbidden")
  )
  ```
- Cek error dengan `errors.Is` / `errors.As`, bukan perbandingan string.
- Jangan log lalu `return nil`. Pilih salah satu: tangani atau teruskan.
- Log hanya di boundary (handler/middleware), bukan di setiap layer.

### 1.4 Context
- `context.Context` selalu parameter pertama, jangan disimpan di struct.
- Teruskan `ctx` ke repository, database, dan HTTP client.
- Hormati cancellation dan deadline; jangan abaikan `ctx.Err()`.

### 1.5 Konkurensi dan resource
- Tidak ada global mutable state. Dependency lewat constructor.
- Selalu `defer rows.Close()`, `defer resp.Body.Close()`, `defer cancel()`.
- Gunakan `sync.Mutex`/channel secara eksplisit; hindari sharing tanpa sinkronisasi.
- Batasi goroutine dengan `errgroup` atau semaphore bila memproses banyak item.

### 1.6 Gaya bahasa Go
- Gunakan `any` (Go 1.18+), bukan `interface{}`.
- Hindari `naked return` pada fungsi lebih dari beberapa baris.
- Kembalikan struct/value, bukan pointer, kecuali butuh mutasi atau nil.
- Terima interface, kembalikan concrete type.
- Definisikan interface di package yang mengonsumsinya, bukan di provider.
- Gunakan `time.Time` (UTC) untuk waktu, bukan string, di layer domain.
- Uang memakai integer (minor unit) atau `decimal`, jangan `float64`.

### 1.7 Konfigurasi dan secret
- Konfigurasi dibaca dari environment, divalidasi saat startup.
- Jangan hardcode credential, token, atau connection string.
- Jangan pernah log secret, password, token, atau PII.

---

## 2. Struktur Modul (Modulated)

Gunakan arsitektur berbasis fitur (feature/module-based), bukan layer global.
Setiap modul mandiri dan memiliki batas yang jelas.

```text
.
├── cmd/
│   └── api/
│       └── main.go              # entrypoint: wiring, server lifecycle
├── internal/
│   ├── config/                  # load + validate env
│   ├── platform/                # infrastruktur lintas modul
│   │   ├── database/
│   │   ├── storage/             # object storage / filesystem
│   │   ├── logger/
│   │   └── httpserver/
│   ├── shared/                  # utilitas lintas modul
│   │   ├── response/            # envelope JSON + error writer
│   │   ├── validator/
│   │   └── pagination/
│   ├── middleware/              # auth, request id, recover, CORS, logging
│   └── module/
│       ├── user/
│       │   ├── handler.go       # transport HTTP
│       │   ├── service.go       # business logic
│       │   ├── repository.go    # akses data (interface + impl)
│       │   ├── model.go         # entity domain
│       │   ├── dto.go           # request/response DTO
│       │   ├── errors.go        # error domain modul
│       │   └── handler_test.go
│       └── payment/
│           └── ...
├── migrations/
├── go.mod
└── go.sum
```

Aturan modul:
- Satu modul = satu bounded context (`user`, `payment`, `order`).
- Modul tidak boleh mengimpor `internal/` modul lain secara langsung.
  Komunikasi antar modul lewat interface yang dideklarasikan di sisi konsumen.
- `internal/platform` tidak boleh mengimpor `internal/module`.
- `internal/shared` tidak boleh bergantung pada modul bisnis.
- Tidak boleh ada import cycle. Jika muncul, pindahkan kontrak ke package kecil.
- Handler hanya boleh bergantung pada interface service.
- Service hanya boleh bergantung pada interface repository + platform.
- Repository tidak tahu HTTP; tidak menerima `*http.Request`.

### 2.1 Alur dependency
```text
handler -> service -> repository -> database
              \-> platform (storage, logger, dsb)
```
Dependency di-inject dari `main.go` (constructor injection), bukan global.

```go
func main() {
    db := database.MustOpen(cfg.DatabaseURL)

    userRepo := user.NewRepository(db)
    userSvc := user.NewService(userRepo, logger)
    userHandler := user.NewHandler(userSvc)

    r := httpserver.NewRouter(userHandler)
    httpserver.Run(ctx, cfg.Addr, r)
}
```

### 2.2 Layer responsibilities
| Layer      | Boleh melakukan                              | Tidak boleh                       |
| ---------- | -------------------------------------------- | --------------------------------- |
| handler    | parse/validate input, map error, tulis HTTP  | query DB, business rule kompleks  |
| service    | business rule, transaksi, orkestrasi         | tulis `http.ResponseWriter`       |
| repository | query, persist, mapping row<->entity         | tahu status code / request HTTP   |
| model      | entity murni + invariant                    | tag HTTP, akses I/O               |

---

## 3. Kontrak HTTP Umum

### 3.1 Prinsip
- API versioned: prefix `/api/v1`.
- Resource memakai kata benda plural: `/users`, `/orders`.
- Path hanya berisi resource dan segmen aksi statis. Tidak ada path
  parameter seperti `{id}`, `{schoolId}`, atau `{studentId}`.
- Identifier resource tunggal dikirim sebagai query `id`.
- Scope tenant/parent dikirim sebagai query, misalnya `schoolId`.
- Query parameter identifier ditulis camelCase (`schoolId`, `classId`).
  Parameter pagination mengikuti kontrak proyek (`page`, `per_page`).
- Gunakan `Content-Type: application/json` (kecuali upload).
- Selalu kembalikan JSON yang konsisten, termasuk error.
- Validasi di boundary (handler), jangan percaya input klien.
- Semua endpoint wajib punya context timeout dan recovery middleware.
- Endpoint yang mengubah state harus terautentikasi dan terotorisasi.

### 3.2 Envelope response
Sukses:
```json
{ "data": { "id": "usr_123", "name": "Budi" }, "meta": { "request_id": "req_abc" } }
```
List:
```json
{
  "data": [ { "id": "usr_123" } ],
  "meta": { "page": 1, "limit": 20, "total": 135, "request_id": "req_abc" }
}
```
Error:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "request tidak valid",
    "details": [ { "field": "email", "message": "format email salah" } ]
  },
  "meta": { "request_id": "req_abc" }
}
```

### 3.3 Helper response (package `shared/response`)
```go
func JSON(w http.ResponseWriter, status int, payload any) {
    w.Header().Set("Content-Type", "application/json; charset=utf-8")
    w.WriteHeader(status)
    _ = json.NewEncoder(w).Encode(payload)
}

func Error(w http.ResponseWriter, status int, code, msg string) {
    JSON(w, status, map[string]any{
        "error": map[string]any{"code": code, "message": msg},
    })
}
```

### 3.4 Pemetaan error domain -> HTTP
| Kondisi                | Status | Code                 |
| ---------------------- | ------ | -------------------- |
| input tidak valid      | 400    | `VALIDATION_ERROR`   |
| belum autentikasi      | 401    | `UNAUTHORIZED`       |
| tidak punya akses      | 403    | `FORBIDDEN`          |
| resource tidak ada     | 404    | `NOT_FOUND`          |
| konflik (duplikat)     | 409    | `CONFLICT`           |
| payload terlalu besar  | 413    | `PAYLOAD_TOO_LARGE`  |
| media tidak didukung   | 415    | `UNSUPPORTED_MEDIA`  |
| rate limit             | 429    | `RATE_LIMITED`       |
| error tak terduga      | 500    | `INTERNAL_ERROR`     |

Jangan pernah menampilkan detail internal (SQL, stack trace) ke klien.

### 3.5 Routing (Go 1.22+ `net/http`)
```go
mux := http.NewServeMux()
mux.HandleFunc("GET /api/v1/users", h.ListOrGet)
mux.HandleFunc("POST /api/v1/users", h.Create)
mux.HandleFunc("PUT /api/v1/users", h.Replace)
mux.HandleFunc("PATCH /api/v1/users", h.Update)
mux.HandleFunc("PUT /api/v1/users/upsert", h.Upsert)
mux.HandleFunc("DELETE /api/v1/users", h.Delete)
mux.HandleFunc("POST /api/v1/users/avatar", h.UploadAvatar)
```

`GET /api/v1/users` melayani list dan detail. Handler memilih mode
berdasarkan ada/tidaknya query `id`.

```go
func (h *Handler) ListOrGet(w http.ResponseWriter, r *http.Request) {
    if id := r.URL.Query().Get("id"); id != "" {
        h.getByID(w, r, id)
        return
    }
    h.list(w, r)
}
```

### 3.6 Konvensi Identifier via Query Parameter

Gunakan bentuk berikut secara konsisten:

| Operasi | Method dan path | Query wajib | Query opsional |
| --- | --- | --- | --- |
| List | `GET /api/v1/users` | `schoolId` bila scoped | `page`, `per_page`, `search`, `sort` |
| Detail | `GET /api/v1/users` | `id` | `schoolId` |
| Create | `POST /api/v1/users` | `schoolId` bila scoped | - |
| Replace | `PUT /api/v1/users` | `id` | - |
| Partial update | `PATCH /api/v1/users` | `id` | - |
| Upsert by client ID | `PUT /api/v1/users/upsert` | `id` | `schoolId` |
| Upsert by natural key | `POST /api/v1/users/upsert` | key natural | `schoolId` |
| Delete | `DELETE /api/v1/users` | `id` | - |
| Upload file | `POST /api/v1/users/avatar` | `id` | - |

Aturan:
- Query wajib yang tidak ada atau kosong menghasilkan `400 VALIDATION_ERROR`.
- Hanya query yang terdokumentasi yang diproses. Query tak dikenal ditolak
  `400` agar kontrak tidak ambigu.
- `id` tidak boleh digabung dengan filter list (`page`, `per_page`, `search`,
  `sort`); kombinasi tersebut ditolak `400`.
- Panjang nilai query dibatasi (mis. maksimum 100 karakter) dan `per_page`
  maksimum 100.
- Segmen aksi (`upsert`, `avatar`) bersifat statis dan harus di-whitelist.
- Nilai query wajib di-URL-encode oleh klien.
- Jangan memakai query untuk data sensitif (password, token, PII).
- `schoolId` pada operasi single-resource bersifat opsional; bila dikirim,
  server wajib memvalidasi kecocokannya dengan resource.

---

## 4. GET

### 4.1 GET detail
- `GET /api/v1/users?id=usr_123`
- Aman (safe) dan idempotent. Tidak boleh mengubah state.
- Status: `200` sukses, `400` id tidak valid, `404` tidak ditemukan.

```go
func (h *Handler) getByID(w http.ResponseWriter, r *http.Request, id string) {
    if id == "" {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "id wajib diisi")
        return
    }

    user, err := h.svc.GetByID(r.Context(), id)
    if err != nil {
        h.writeError(w, err)
        return
    }
    response.JSON(w, http.StatusOK, map[string]any{"data": toUserResponse(user)})
}
```

### 4.2 GET list
- `GET /api/v1/users?schoolId=sch_123&page=1&per_page=20&sort=-created_at&search=budi`
- Wajib pagination. `per_page` default 20, maksimum 100.
- `sort` memakai whitelist kolom; format `-field` untuk descending.
- Filter harus di-whitelist, jangan interpolasi langsung ke query.
- Status: `200` sukses, `400` parameter tidak valid.

```go
type ListParams struct {
    SchoolID string
    Page     int
    PerPage  int
    Sort     string
    Search   string
}

func parseListParams(r *http.Request) (ListParams, error) {
    q := r.URL.Query()
    page, err := parseIntDefault(q.Get("page"), 1)
    if err != nil {
        return ListParams{}, err
    }
    perPage, err := parseIntDefault(q.Get("per_page"), 20)
    if err != nil {
        return ListParams{}, err
    }
    if perPage < 1 || perPage > 100 {
        return ListParams{}, errors.New("per_page harus antara 1 dan 100")
    }
    return ListParams{
        SchoolID: q.Get("schoolId"),
        Page:     page,
        PerPage:  perPage,
        Sort:     q.Get("sort"),
        Search:   q.Get("search"),
    }, nil
}
```

Aturan list:
- Jangan pernah mengembalikan seluruh tabel tanpa batas.
- Sertakan `meta.total` atau gunakan cursor pagination untuk data besar.
- Gunakan index database untuk kolom filter/sort yang dipakai.

---

## 5. POST (Create)

- `POST /api/v1/users?schoolId=sch_123` (bila resource scoped ke sekolah)
- Membuat resource baru; server menentukan ID (kecuali desain menyatakan lain).
- Tidak idempotent secara default. Jika klien butuh retry aman, dukung
  header `Idempotency-Key`.
- Status: `201 Created` + header `Location: /api/v1/users?id=usr_123`.
- Error: `400` validasi, `409` duplikat, `415` content-type salah.

```go
type CreateUserRequest struct {
    Name  string `json:"name"  validate:"required,min=1,max=100"`
    Email string `json:"email" validate:"required,email"`
}

func (h *Handler) Create(w http.ResponseWriter, r *http.Request) {
    schoolID := r.URL.Query().Get("schoolId")

    var req CreateUserRequest
    if err := decodeJSON(r, &req); err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", err.Error())
        return
    }
    if err := validate(req); err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", err.Error())
        return
    }

    user, err := h.svc.Create(r.Context(), schoolID, req)
    if err != nil {
        h.writeError(w, err)
        return
    }

    w.Header().Set("Location", "/api/v1/users?id="+user.ID)
    response.JSON(w, http.StatusCreated, map[string]any{"data": toUserResponse(user)})
}
```

Aturan POST:
- Tolak body kosong/tidak dikenal (`DisallowUnknownFields`).
- Batasi ukuran body dengan `http.MaxBytesReader`.
- Jangan mengembalikan `200` untuk pembuatan resource baru; gunakan `201`.

---

## 6. PUT (Full Replace)

- `PUT /api/v1/users?id=usr_123`
- Mengganti seluruh representasi resource. Field yang tidak dikirim dianggap
  dihapus/di-reset ke nilai default.
- Idempotent: request identik berulang menghasilkan state sama.
- Status: `200 OK` (dengan body) atau `204 No Content`.
- Jika resource tidak ada: `404 Not Found` (PUT strict, bukan upsert).
- Semua field wajib divalidasi sebagai representasi lengkap.

```go
type ReplaceUserRequest struct {
    Name  string `json:"name"  validate:"required,min=1,max=100"`
    Email string `json:"email" validate:"required,email"`
    Age   int    `json:"age"   validate:"gte=0,lte=150"`
}

func (h *Handler) Replace(w http.ResponseWriter, r *http.Request) {
    id := r.URL.Query().Get("id")
    if id == "" {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "id wajib diisi")
        return
    }

    var req ReplaceUserRequest
    if err := decodeJSON(r, &req); err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", err.Error())
        return
    }

    user, err := h.svc.Replace(r.Context(), id, req)
    if err != nil {
        h.writeError(w, err)
        return
    }
    response.JSON(w, http.StatusOK, map[string]any{"data": toUserResponse(user)})
}
```

Aturan PUT:
- Jangan mencampur semantik replace dengan partial update.
- Jangan gunakan PUT untuk operasi non-idempotent.

---

## 7. PATCH (Partial Update)

- `PATCH /api/v1/users?id=usr_123`
- Mengubah sebagian field saja. Field yang tidak dikirim tidak diubah.
- Gunakan pointer atau `Optional[T]` untuk membedakan "tidak dikirim" vs
  "dikirim sebagai zero value".
- Format yang disarankan: JSON Merge Patch (`application/merge-patch+json`).
  Jika memakai `application/json`, dokumentasikan semantik field secara eksplisit.
- Merge patch bersifat idempotent.
- Status: `200 OK`, `400` validasi, `404` tidak ada, `409` konflik.

```go
type UpdateUserRequest struct {
    Name  *string `json:"name,omitempty"`
    Email *string `json:"email,omitempty"`
    Age   *int    `json:"age,omitempty"`
}

func (h *Handler) Update(w http.ResponseWriter, r *http.Request) {
    id := r.URL.Query().Get("id")
    if id == "" {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "id wajib diisi")
        return
    }

    var req UpdateUserRequest
    if err := decodeJSON(r, &req); err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", err.Error())
        return
    }

    user, err := h.svc.Update(r.Context(), id, req)
    if err != nil {
        h.writeError(w, err)
        return
    }
    response.JSON(w, http.StatusOK, map[string]any{"data": toUserResponse(user)})
}
```

Aturan PATCH:
- Jangan menimpa field yang tidak dikirim dengan zero value.
- Tolak patch kosong (`{}`) dengan `400` bila tidak bermakna.
- Jangan mengizinkan klien mengubah field terlarang (mis. `id`, `created_at`).
- Update di service harus atomik dan memvalidasi invariant akhir.

---

## 8. Upsert (Create-or-Update)

Upsert = buat jika belum ada, perbarui jika sudah ada. Wajib idempotent.

### 8.1 Dua pola yang diizinkan
1. **Upsert berbasis ID klien** (klien menentukan kunci):
   `PUT /api/v1/users/upsert?id=usr_123`
   - `201 Created` + `Location` jika dibuat.
   - `200 OK` jika diperbarui.
2. **Upsert berbasis natural key** (mis. `email`, `external_id`):
   `POST /api/v1/users/upsert?email=budi@example.com`
   - `201` jika dibuat, `200` jika diperbarui.

Jangan membuat dua endpoint dengan semantik upsert yang saling bertabrakan.

### 8.2 Aturan
- Operasi harus atomik. Gunakan constraint unik + query upsert database:
  - PostgreSQL: `INSERT ... ON CONFLICT (key) DO UPDATE SET ...`
  - MySQL: `INSERT ... ON DUPLICATE KEY UPDATE ...`
- Jangan implementasi "SELECT lalu INSERT/UPDATE" tanpa transaksi/constraint;
  rawan race condition.
- Kembalikan status yang membedakan created vs updated.
- Validasi payload sama ketatnya dengan create/replace.
- Idempotency-Key didukung untuk retry aman.

```go
type UpsertUserRequest struct {
    Name  string `json:"name"  validate:"required,min=1,max=100"`
    Email string `json:"email" validate:"required,email"`
}

// service
func (s *Service) Upsert(ctx context.Context, id string, req UpsertUserRequest) (User, bool, error) {
    // bool = created
    return s.repo.Upsert(ctx, id, req)
}

// handler
func (h *Handler) Upsert(w http.ResponseWriter, r *http.Request) {
    id := r.URL.Query().Get("id")
    var req UpsertUserRequest
    if err := decodeJSON(r, &req); err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", err.Error())
        return
    }

    user, created, err := h.svc.Upsert(r.Context(), id, req)
    if err != nil {
        h.writeError(w, err)
        return
    }

    status := http.StatusOK
    if created {
        status = http.StatusCreated
        w.Header().Set("Location", "/api/v1/users?id="+user.ID)
    }
    response.JSON(w, status, map[string]any{"data": toUserResponse(user)})
}
```

---

## 9. DELETE

- `DELETE /api/v1/users?id=usr_123`
- Menghapus resource. Idempotent: menghapus resource yang sudah tidak ada
  tetap menghasilkan state akhir yang sama.
- Status yang disarankan:
  - `204 No Content` sukses (tanpa body).
  - `404 Not Found` jika kebijakan API memilih strict.
  - `409 Conflict` jika resource masih direferensikan (FK/dependency).
- Pilih satu kebijakan (204-idempotent atau 404-strict) dan konsisten.

```go
func (h *Handler) Delete(w http.ResponseWriter, r *http.Request) {
    id := r.URL.Query().Get("id")
    if id == "" {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "id wajib diisi")
        return
    }
    if err := h.svc.Delete(r.Context(), id); err != nil {
        h.writeError(w, err)
        return
    }
    w.WriteHeader(http.StatusNoContent)
}
```

Aturan DELETE:
- Soft delete (`deleted_at`) wajib mengecualikan data terhapus di semua query baca.
- Jangan mengizinkan hard delete data yang masih punya relasi tanpa aturan jelas.
- Operasi massal (`DELETE /users?ids=...`) harus dibatasi dan diaudit.
- Selalu audit siapa menghapus apa.

---

## 10. File Upload

### 10.1 Kontrak
- `POST /api/v1/users/avatar?id=usr_123` dengan `multipart/form-data`, field `file`.
- Multiple file: field `files` (array) atau endpoint terpisah.
- Content-Type request: `multipart/form-data`; jangan menerima JSON untuk upload.
- Status: `201 Created` + metadata file, atau `200 OK` jika mengganti file lama.

Response:
```json
{
  "data": {
    "id": "file_123",
    "filename": "avatar.png",
    "content_type": "image/png",
    "size": 24576,
    "url": "https://cdn.example.com/u/usr_123/abc123.png"
  }
}
```

### 10.2 Aturan validasi dan keamanan
- Batasi ukuran total request: `r.Body = http.MaxBytesReader(w, r.Body, maxBytes)`.
- Batasi ukuran per file dan jumlah file.
- Deteksi tipe file dari isi (sniffing `http.DetectContentType` / magic bytes),
  jangan hanya percaya `Content-Type` atau ekstensi dari klien.
- Whitelist MIME yang diizinkan (mis. `image/png`, `image/jpeg`, `application/pdf`).
- Tolak path traversal: jangan pakai nama file klien sebagai path.
- Generate nama file acak dan aman (UUID/hash) + ekstensi dari tipe terdeteksi.
- Simpan di object storage (S3/GCS/MinIO) bila tersedia; filesystem hanya untuk lokal.
- Jangan memuat seluruh file ke memori. Stream dengan `io.Copy` / `io.Reader`.
- Simpan metadata (owner, size, content type, checksum) di database.
- Scan malware bila menerima file dari publik (opsional, sesuai kebutuhan).
- Terapkan otorisasi: user hanya boleh upload untuk resource miliknya.
- Sajikan file lewat URL bertanda tangan atau endpoint terproteksi, bukan path mentah.

### 10.3 Contoh handler
```go
const maxUploadBytes = 10 << 20 // 10 MiB

var allowedTypes = map[string]string{
    "image/png":  ".png",
    "image/jpeg": ".jpg",
    "image/webp": ".webp",
}

func (h *Handler) UploadAvatar(w http.ResponseWriter, r *http.Request) {
    id := r.URL.Query().Get("id")
    if id == "" {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "id wajib diisi")
        return
    }

    r.Body = http.MaxBytesReader(w, r.Body, maxUploadBytes)

    if err := r.ParseMultipartForm(maxUploadBytes); err != nil {
        response.Error(w, http.StatusRequestEntityTooLarge, "PAYLOAD_TOO_LARGE", "file terlalu besar")
        return
    }

    file, header, err := r.FormFile("file")
    if err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "field 'file' wajib ada")
        return
    }
    defer file.Close()

    buf := make([]byte, 512)
    if _, err := file.Read(buf); err != nil {
        response.Error(w, http.StatusBadRequest, "VALIDATION_ERROR", "gagal membaca file")
        return
    }
    if _, err := file.Seek(0, io.SeekStart); err != nil {
        response.Error(w, http.StatusInternalServerError, "INTERNAL_ERROR", "gagal memproses file")
        return
    }

    contentType := http.DetectContentType(buf)
    if _, ok := allowedTypes[contentType]; !ok {
        response.Error(w, http.StatusUnsupportedMediaType, "UNSUPPORTED_MEDIA", "tipe file tidak didukung")
        return
    }

    stored, err := h.svc.StoreAvatar(r.Context(), id, file, header.Size, contentType)
    if err != nil {
        h.writeError(w, err)
        return
    }

    response.JSON(w, http.StatusCreated, map[string]any{"data": stored})
}
```

Aturan tambahan:
- Bersihkan file sementara (`defer os.Remove`) jika memakai `os.TempDir`.
- Set timeout untuk upload ke storage eksternal.
- Kembalikan `413` untuk melebihi batas, `415` untuk tipe tidak didukung.
- Jangan menyimpan file di direktori yang dapat dieksekusi.

---

## 11. Validasi Input

- Validasi di handler sebelum memanggil service.
- Validasi bisnis (invariant) di service.
- Gunakan tag `validate` (go-playground/validator) atau validator internal.
- Tolak field tak dikenal: `decoder.DisallowUnknownFields()`.
- Batasi body: `http.MaxBytesReader`.
- Validasi query parameter dengan whitelist yang sama ketatnya dengan body.
- Jangan pernah menaruh pesan error internal mentah ke response.

```go
var allowedListQueries = map[string]struct{}{
    "schoolId": {},
    "page":     {},
    "per_page": {},
    "search":   {},
    "sort":     {},
}

func validateQuery(r *http.Request, allowed map[string]struct{}) error {
    for key := range r.URL.Query() {
        if _, ok := allowed[key]; !ok {
            return fmt.Errorf("query %q tidak dikenal", key)
        }
    }
    return nil
}

func decodeJSON(r *http.Request, dst any) error {
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()
    if err := dec.Decode(dst); err != nil {
        return fmt.Errorf("body JSON tidak valid: %w", err)
    }
    if dec.More() {
        return errors.New("body hanya boleh berisi satu objek JSON")
    }
    return nil
}
```

---

## 12. Database dan Repository

- Gunakan `database/sql` + driver, atau `pgx` untuk PostgreSQL.
- Semua query memakai parameter binding (`$1`, `?`); dilarang string concatenation.
- Gunakan transaksi untuk operasi multi-tabel: `BeginTx`, `defer Rollback`,
  `Commit` eksplisit.
- Repository mengembalikan error domain (`ErrNotFound`), bukan `sql.ErrNoRows` mentah.
- Mapping row -> entity terpusat di repository.
- Sertakan `LIMIT` pada semua query list.
- Migrasi database versioned dan dapat di-rollback.

---

## 13. Middleware Wajib

- `Recover`: ubah panic menjadi `500` dan log stack trace.
- `RequestID`: hasilkan/teruskan `X-Request-ID`, masukkan ke context dan log.
- `Logger`: structured logging (`slog`) dengan method, path, status, durasi.
- `Auth`: validasi token, isi identity ke context.
- `Authorization`: cek akses per resource (bukan hanya per role).
- `Timeout`: batasi durasi request.
- `CORS`: whitelist origin, jangan `*` untuk endpoint ber-credential.
- `RateLimit`: untuk endpoint publik/auth.

---

## 14. Logging dan Observability

- Gunakan `log/slog` structured logging.
- Field wajib: `request_id`, `method`, `path`, `status`, `duration_ms`.
- Jangan log body mentah yang mungkin berisi PII/secret.
- Bedakan level: `Debug` (detail dev), `Info` (event bisnis), `Warn`, `Error`.
- Tambahkan health check: `GET /healthz` (liveness), `GET /readyz` (readiness).
- Ekspos metrik dasar (latency, error rate) bila tersedia.

---

## 15. Testing

- Setiap handler punya test dengan `httptest`.
- Gunakan table-driven test.
- Test minimal: happy path, validasi gagal, tidak ditemukan, konflik, unauthorized.
- Repository diuji terhadap database nyata (testcontainer) atau mock interface.
- Service diuji dengan mock repository.
- Jalankan `go test ./... -race -count=1`.
- Coverage bukan tujuan utama; perilaku dan edge case yang penting.

```go
func TestCreateUser(t *testing.T) {
    tests := []struct {
        name       string
        body       string
        wantStatus int
    }{
        {"valid", `{"name":"Budi","email":"budi@example.com"}`, http.StatusCreated},
        {"email salah", `{"name":"Budi","email":"bukan-email"}`, http.StatusBadRequest},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // setup handler + httptest.NewRequest + ResponseRecorder
        })
    }
}
```

---

## 16. Checklist Sebelum Selesai

- [ ] `gofmt`, `go vet`, `golangci-lint` bersih.
- [ ] `go test ./... -race` lulus.
- [ ] Modul tidak saling mengimpor langsung; tidak ada import cycle.
- [ ] Handler tipis; business logic di service; query di repository.
- [ ] `context.Context` diteruskan dan dipakai.
- [ ] Error dibungkus dan dipetakan ke status HTTP yang benar.
- [ ] Tidak ada path parameter; identifier memakai query `id`.
- [ ] Query `schoolId`/tenant divalidasi dan tidak bocor lintas sekolah.
- [ ] Query tak dikenal ditolak `400`; query wajib divalidasi.
- [ ] GET aman & idempotent; list wajib pagination.
- [ ] POST mengembalikan `201` + `Location: /api/v1/<resource>?id=<id>`.
- [ ] PUT = replace penuh & idempotent; tidak ada field parsial.
- [ ] PATCH = partial; field tak dikirim tidak berubah.
- [ ] Upsert atomik, idempotent, membedakan `200` vs `201`.
- [ ] DELETE konsisten (204/404) dan audit tercatat.
- [ ] Upload: batas ukuran, sniff MIME, nama file aman, streaming, otorisasi.
- [ ] Tidak ada secret/PII di log atau response.
- [ ] Kontrak API terdokumentasi dan sesuai implementasi.
