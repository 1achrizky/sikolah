# UI Flow — Sprint 1 (MN1 Platform Foundation)

> **Sprint:** `MN1-Platform-Foundation/Sprints/Sprint_1`
> **Sumber:** README proyek, README menu, README sprint, MoM, dan implementasi nyata
> backend di `backend/`.
> **Bahasa:** Indonesia.
> **Catatan:** Dokumen ini adalah kontrak alur UI, bukan implementasi. Semua
> endpoint yang dirujuk didefinisikan di [`API_Contract.md`](API_Contract.md).

## Peran

| Kode peran | Nama tampilan | Cakupan |
|---|---|---|
| `super_admin` | Super Admin | Akun platform, tanpa sekolah |
| `admin_sekolah` | Admin Sekolah | Satu sekolah (akun terikat) |
| `guru` | Guru | Satu sekolah (akun terikat) |
| `staf` | Staf/TU | Satu sekolah (akun terikat); tanpa hak kelola pengguna |
| `siswa` | Siswa | Satu sekolah (akun terikat) |
| `wali_siswa` | Wali Siswa | Satu sekolah (akun terikat) |

Peran bersifat tetap (enam peran) dan **tidak** dapat dikustomisasi per sekolah.

## Prinsip Umum

- Pengguna login dengan email + password dan menerima bearer token opaque.
  Token disimpan klien; server hanya menyimpan hash token.
- Email boleh sama di sekolah berbeda, tetapi password setiap akun dengan email
  tersebut wajib berbeda; kombinasi email + password menentukan akun.
- Akun baru dibuat berstatus `invited` tanpa password. Pemilik menerima email
  berisi tautan sekali pakai untuk menetapkan password sendiri; tidak ada
  password sementara yang dikirim lewat email.
- Identitas sesi aktif (`GET /auth/me`) memuat `isSuperAdmin` dan **satu**
  sekolah (sekolah + peran). Tidak ada pemilih sekolah setelah login.
- Email unik per sekolah: email yang sama boleh dipakai di sekolah berbeda,
  dengan password yang wajib berbeda antar-akun.
- Semua akses data sekolah wajib menyertakan konteks sekolah (`schoolId` atau
  `id` sekolah). Penolakan akses lintas sekolah dilakukan server (`403` untuk
  bukan anggota, `404` untuk ketidakcocokan `schoolId`/resource), bukan
  sekadar disembunyikan UI.
- Envelope sukses: `{ "data": ... }`; list: `{ "data": [...], "meta": {...} }`;
  error: `{ "error": { "code", "message", "details" } }`.

---

## 1. Login

- **Role:** semua pengguna terdaftar (belum terautentikasi).
- **Entry point:** halaman login aplikasi.
- **Steps:**
  1. Pengguna membuka halaman login.
  2. Mengisi `email` dan `password`.
  3. Menekan tombol masuk.
  4. Sistem memanggil `POST /api/v1/auth/login`.
  5. Jika berhasil, token disimpan lalu sistem memanggil `GET /api/v1/auth/me`
     dan masuk ke halaman sesuai peran.
  6. Tidak ada pemilihan sekolah setelah login; sekolah berasal dari akun.
- **Akun belum diaktivasi:** akun berstatus `invited` belum punya password,
  sehingga login selalu gagal dengan `401` generik. Pengguna diarahkan ke
  "Belum punya password? Gunakan tautan undangan di email Anda."
- **States:**
  - **loading:** tombol masuk nonaktif, indikator proses tampil.
  - **empty:** form kosong; validasi klien untuk email/password wajib.
  - **error:** `400 VALIDATION_ERROR` (field tidak valid),
    `401 UNAUTHORIZED` ("email atau password salah"),
    `403 FORBIDDEN` ("Akun tidak aktif"). Pesan tidak membocorkan kredensial
    atau keberadaan email.
  - **success:** token tersimpan, identitas sesi dimuat, navigasi berlanjut.
- **Lupa password:** tautan "Lupa password?" menuju alur 14.
- **Aktivasi akun:** tautan dari email undangan menuju alur 16.
- **API:** `POST /api/v1/auth/login`, `GET /api/v1/auth/me`.

## 2. Konteks Sekolah dari Sesi

- **Role:** semua pengguna yang sudah login.
- **Entry point:** setelah login; konteks dimuat dari `GET /api/v1/auth/me`.
- **Steps:**
  1. UI membaca sekolah dan peran dari `GET /api/v1/auth/me`.
  2. Jika `isSuperAdmin = true`, UI menampilkan mode platform tanpa sekolah
     aktif; Super Admin memilih sekolah secara eksplisit saat membuka data
     operasional lewat `GET /api/v1/schools`.
  3. Jika bukan Super Admin, akun hanya memiliki satu sekolah; UI langsung
     memakai sekolah tersebut sebagai konteks aktif.
  4. Konteks sekolah dikirim sebagai query `schoolId` / `id` pada setiap
     permintaan data sekolah.
- **States:**
  - **loading:** skeleton pada area header.
  - **empty:** akun tanpa sekolah (selain Super Admin) dianggap data tidak
    valid; tampilkan pesan "Akun belum terhubung ke sekolah" dan arahkan ke
    Admin Sekolah.
  - **error:** `401` → sesi habis, arahkan ke login; error jaringan → tombol
    coba lagi.
  - **success:** nama sekolah aktif tampil di header.
- **API:** `GET /api/v1/auth/me`, `GET /api/v1/schools` (khusus Super Admin),
  `GET /api/v1/schools?id=`.

## 3. Super Admin — Daftar dan Buat Sekolah

- **Role:** `super_admin`.
- **Entry point:** menu Platform → Sekolah.
- **Steps:**
  1. UI memuat daftar sekolah: `GET /api/v1/schools?page=&per_page=&search=&status=`.
  2. Pengguna dapat mencari berdasarkan nama dan memfilter status
     (`active`/`inactive`).
  3. Pengguna menekan "Tambah Sekolah", mengisi `name`, `slug`, dan `status`
     (default `active`).
  4. UI memanggil `POST /api/v1/schools`.
  5. Setelah `201`, baris sekolah baru muncul di daftar; `Location` menunjuk
     detail (`/api/v1/schools?id=<id>`).
  6. Pengguna dapat membuka detail: `GET /api/v1/schools?id=<id>`.
- **States:**
  - **loading:** tabel menampilkan skeleton.
  - **empty:** "Belum ada sekolah"; tombol tambah tetap tampil.
  - **error:** `400` validasi (nama/slug), `409` slug sudah dipakai, `403`
    bukan Super Admin, error jaringan.
  - **success:** toast "Sekolah dibuat", daftar diperbarui.
- **API:** `GET /api/v1/schools`, `POST /api/v1/schools`,
  `GET /api/v1/schools?id=`.

## 4. Super Admin — Ubah Profil dan Status Sekolah

- **Role:** `super_admin`.
- **Entry point:** detail sekolah → "Edit".
- **Steps:**
  1. UI memuat detail `GET /api/v1/schools?id=<id>`.
  2. Pengguna mengubah `name`, `slug`, dan/atau `status`.
  3. UI memanggil `PATCH /api/v1/schools?id=<id>`.
  4. Perubahan tersimpan dan detail diperbarui.
- **States:**
  - **loading:** form terisi setelah detail dimuat.
  - **empty:** minimal satu field harus berubah; jika tidak, tombol simpan
    nonaktif.
  - **error:** `400` (tidak ada field berubah / format slug), `409` slug
    bentrok, `404` sekolah tidak ditemukan, `403`.
  - **success:** toast "Perubahan disimpan".
- **API:** `GET /api/v1/schools?id=`, `PATCH /api/v1/schools?id=`.

## 5. Super Admin — Katalog dan Aktivasi Modul Sekolah

- **Role:** `super_admin`.
- **Entry point:** detail sekolah → tab "Modul", atau menu Platform → Modul.
- **Steps:**
  1. UI memuat katalog seluruh modul aktif: `GET /api/v1/modules`
     (khusus Super Admin).
  2. UI memuat status aktivasi untuk sekolah terpilih:
     `GET /api/v1/school-modules?schoolId=<id>`.
  3. UI menampilkan daftar modul dengan switch `enabled` per modul.
  4. Pengguna mengubah satu atau beberapa switch.
  5. UI mengirim seluruh perubahan sebagai
     `PUT /api/v1/school-modules?schoolId=<id>` dengan body
     `{ "modules": [{ "code", "enabled" }, ...] }`.
  6. Respons berisi daftar modul terbaru; UI menyegarkan tampilan.
- **States:**
  - **loading:** daftar modul dan switch dalam mode baca.
  - **empty:** katalog kosong (belum di-seed) → pesan "Katalog modul belum
    tersedia"; tombol simpan nonaktif.
  - **error:** `400` kode modul tidak dikenal, `403` bukan Super Admin,
    `404` sekolah tidak ditemukan.
  - **success:** switch tersimpan, toast "Modul sekolah diperbarui".
- **API:** `GET /api/v1/modules`, `GET /api/v1/school-modules?schoolId=`,
  `PUT /api/v1/school-modules?schoolId=`.
- **Open:** pengelolaan katalog (tambah/ubah/nonaktifkan modul) tidak tersedia
  lewat API pada Sprint 1; katalog di-seed dari README. 9 modul awal:
  absensi, jadwal, master_siswa, master_guru, cbt, spp, penerimaan_siswa_baru,
  eraport, assets.
  Kebijakan respons untuk mengakses fitur modul nonaktif (`403` vs `404`) masih
  **Open**.

## 6. Admin Sekolah — Daftar, Tambah, dan Undang Pengguna

- **Role:** `admin_sekolah` (dan `super_admin` untuk sekolah yang dipilih).
- **Entry point:** menu Sekolah → Pengguna.
- **Steps:**
  1. UI memakai konteks `schoolId` aktif.
  2. UI memuat daftar pengguna:
     `GET /api/v1/users?schoolId=<id>&page=&per_page=&search=&role=&status=`.
  3. Pengguna dapat mencari nama/email serta memfilter peran dan status.
  4. Pengguna menekan "Tambah Pengguna", mengisi `name`, `email`, dan `roles`
     (minimal satu). Akun baru selalu dibuat berstatus `invited`; `status`
     hanya boleh diubah setelah akun aktif.
  5. UI memanggil `POST /api/v1/users?schoolId=<id>`.
  6. Respons `201` memuat data pengguna dan `invitationSent`. Jika email
     berhasil dikirim, UI menampilkan "Undangan dikirim ke <email>". Jika
     gagal, UI menampilkan tombol "Kirim ulang undangan".
  7. Daftar pengguna disegarkan; baris akun `invited` menampilkan aksi
     "Kirim ulang undangan".
  8. Untuk mengundang semua akun `invited` sekaligus, UI memanggil
     `POST /api/v1/user-invitations?schoolId=<id>` dengan
     `sendToAllInvited = true`.
- **States:**
  - **loading:** tabel dan form dalam mode proses.
  - **empty:** "Belum ada pengguna di sekolah ini"; tombol tambah tampil.
  - **error:** `400` validasi (nama/email/roles), `403` bukan Admin Sekolah,
    `404` sekolah tidak ditemukan, `409` email sudah dipakai di sekolah itu.
  - **success:** undangan terkirim; daftar diperbarui.
- **API:** `GET /api/v1/users?schoolId=`, `POST /api/v1/users?schoolId=`,
  `POST /api/v1/user-invitations?schoolId=`.
- **Catatan:** email undangan berisi tautan sekali pakai untuk menetapkan
  password sendiri; password tidak pernah dikirim lewat email. Bila satu email
  dipakai di beberapa sekolah, setiap akun menerima email dan tautan terpisah.
  Akun berstatus `invited` belum dapat login. Wali murid tanpa email tidak
  dibuatkan akun sampai email diisi. Admin Sekolah tidak boleh menetapkan peran
  `super_admin` (403). Pengiriman undangan dicatat di audit log.

## 7. Admin Sekolah — Ubah Peran, Status, dan Nonaktifkan Pengguna

- **Role:** `admin_sekolah` (dan `super_admin`).
- **Entry point:** baris pengguna → "Edit" / "Nonaktifkan".
- **Steps:**
  1. UI membuka detail pengguna dari data daftar (tidak ada endpoint detail
     pengguna terpisah).
  2. Pengguna mengubah `name`, `email`, `roles`, dan/atau `status`. Untuk akun
     `invited`, pilihan status dinonaktifkan sampai aktivasi selesai.
  3. UI memanggil `PATCH /api/v1/users?id=<userId>&schoolId=<schoolId>`.
  4. Untuk menonaktifkan, UI menampilkan konfirmasi lalu memanggil
     `DELETE /api/v1/users?id=<userId>&schoolId=<schoolId>`.
  5. Daftar pengguna disegarkan setelah sukses.
- **States:**
  - **loading:** tombol simpan/hapus nonaktif selama proses.
  - **empty:** minimal satu field berubah; jika tidak, tombol simpan nonaktif.
  - **error:** `400` (tidak ada field berubah / validasi), `403` (mengubah
    Super Admin, menetapkan `super_admin`, bukan Admin Sekolah), `404`
    (pengguna bukan anggota sekolah), `409` (email bentrok, atau menonaktifkan
    admin terakhir sekolah).
  - **success:** toast "Pengguna diperbarui" / "Pengguna dinonaktifkan".
- **API:** `PATCH /api/v1/users?id=`, `DELETE /api/v1/users?id=`.
- **Catatan:** `DELETE` adalah soft delete: pengguna ditandai `deleted_at`,
  status menjadi `inactive`, dan seluruh sesinya dihapus. Admin terakhir yang
  aktif tidak boleh dinonaktifkan (`409`). Status `invited` tidak dapat
  ditetapkan manual lewat `PATCH`; akun menjadi `active` hanya lewat aktivasi
  undangan.

## 8. Super Admin — Kelola Pengguna Lintas Sekolah

- **Role:** `super_admin`.
- **Entry point:** menu Platform → Pengguna, setelah memilih sekolah.
- **Steps:**
  1. Super Admin memilih sekolah dari daftar `GET /api/v1/schools`.
  2. UI memuat dan mengelola pengguna sekolah tersebut memakai alur 6 dan 7
     dengan `schoolId` sekolah terpilih.
  3. Super Admin boleh menetapkan peran `super_admin` dan boleh mengubah atau
     menonaktifkan akun berperan `super_admin`. Catatan: hak platform Super
     Admin berasal dari `users.is_super_admin`, bukan dari peran membership;
     penugasan peran `super_admin` saja tidak menaikkan hak platform.
- **States:** sama dengan alur 6 dan 7.
- **API:** `GET /api/v1/schools`, `GET /api/v1/users?schoolId=`,
  `POST /api/v1/users?schoolId=`, `PATCH /api/v1/users?id=`,
  `DELETE /api/v1/users?id=`.
- **Keputusan:** Super Admin boleh mengakses penuh data operasional sekolah.
  Setiap baca lintas sekolah dicatat di audit log.

## 9. Melihat Profil Sekolah (Admin Sekolah)

- **Role:** `admin_sekolah`, `guru`, `staf`, `siswa`, `wali_siswa` (anggota sekolah).
- **Entry point:** menu Sekolah → Profil.
- **Steps:**
  1. UI memanggil `GET /api/v1/schools?id=<schoolId>`.
  2. Profil sekolah ditampilkan sesuai keanggotaan.
  3. Admin Sekolah dapat mengubah `name` dan `slug` lewat
     `PATCH /api/v1/schools?id=<schoolId>`.
- **States:**
  - **loading:** skeleton profil.
  - **empty:** tidak berlaku (profil selalu ada bila anggota).
  - **error:** `403` bukan anggota, `404` sekolah tidak ditemukan.
  - **success:** profil tampil; perubahan tersimpan.
- **API:** `GET /api/v1/schools?id=`, `PATCH /api/v1/schools?id=`.
- **Catatan:** Admin Sekolah **tidak boleh** mengubah `status` sekolah (403).
  Perubahan status hanya untuk Super Admin karena menentukan akses layanan
  sekolah terhadap pemilik aplikasi (Q-MN1-5).

## 10. Logout dan Sesi Berakhir

- **Role:** semua pengguna terautentikasi.
- **Entry point:** menu akun → "Keluar".
- **Steps:**
  1. Pengguna menekan "Keluar".
  2. UI memanggil `POST /api/v1/auth/logout`.
  3. Server menghapus sesi; token langsung tidak berlaku.
  4. UI menghapus token di klien dan mengarahkan ke halaman login.
- **States:**
  - **loading:** tombol keluar nonaktif.
  - **empty:** tidak berlaku.
  - **error:** `401` sesi sudah tidak valid → tetap bersihkan state klien dan
    arahkan ke login; error jaringan → tampilkan opsi coba lagi.
  - **success:** `204 No Content`, kembali ke login.
- **API:** `POST /api/v1/auth/logout`.

## 11. Penjagaan Akses dan Isolasi Tenant

- **Role:** semua pengguna; ditegakkan server.
- **Entry point:** setiap navigasi dan setiap permintaan data sekolah.
- **Steps:**
  1. UI hanya menampilkan menu yang sesuai peran dan modul aktif sekolah.
  2. Setiap permintaan data sekolah mengirim `schoolId`/`id` sekolah aktif.
  3. Server memeriksa keanggotaan/peran dan menolak akses lintas sekolah.
  4. Jika respons `401`, UI menghapus token dan mengarahkan ke login.
  5. Jika respons `403`, UI menampilkan pesan "Tidak berwenang" dan tidak
     membuka data.
  6. Jika `404`, UI menampilkan "Data tidak ditemukan".
- **States:** loading global (indikator), error 401/403/404/500 dengan pesan
  yang sesuai.
- **API:** seluruh endpoint terproteksi; khususnya `GET /auth/me`,
  `GET /schools?id=`, `GET /school-modules?schoolId=`,
  `GET /users?schoolId=`.
- **Catatan:** isolasi tenant adalah kontrol server. Menyembunyikan menu di UI
  bukan pengganti otorisasi server.

## 12. Audit Log Akses Data

- **Role:** `super_admin` dan `admin_sekolah`.
- **Entry point:** menu Pengaturan → Audit Log. **Menu disembunyikan** pada
  rilis awal; halaman tetap tersedia lewat rute langsung dan dapat dibuka
  dengan feature flag.
- **Steps:**
  1. Pengguna membuka halaman audit log.
  2. UI memanggil `GET /api/v1/audit-logs?schoolId=<id>&page=&per_page=&action=&from=&to=`.
  3. Admin Sekolah melihat log untuk sekolahnya; Super Admin dapat melihat log
     semua sekolah dan memfilter `schoolId`.
  4. Setiap baris menampilkan aktor, aksi, resource, waktu, sumber (IP), dan
     hasil.
- **States:**
  - **loading:** skeleton tabel.
  - **empty:** "Belum ada aktivitas tercatat".
  - **error:** `403` bukan Admin Sekolah sekolah tersebut; `401` sesi habis.
  - **success:** tabel log tampil, filter dan paginasi bekerja.
- **API:** `GET /api/v1/audit-logs?schoolId=`.
- **Catatan:** yang dicatat hanya aksi ubah/hapus semua peran dan baca lintas
  sekolah oleh Super Admin. Baca biasa pengguna sekolah tidak dicatat. Endpoint
  dan izin tetap aktif meskipun menunya disembunyikan.

## 13. Ganti Password

- **Role:** semua pengguna terautentikasi yang sudah aktivasi akun.
- **Entry point:** menu Akun → Ganti Password.
- **Steps:**
  1. Pengguna mengisi `currentPassword`, `newPassword`, dan konfirmasi.
  2. UI memvalidasi kebijakan password: minimal 10 karakter, mengandung huruf
     besar, huruf kecil, angka, dan karakter khusus.
  3. UI memanggil `POST /api/v1/auth/change-password`.
  4. Server memverifikasi password saat ini, menerapkan kebijakan password, lalu
     menolak password baru yang sama dengan password akun lain yang memakai
     email sama.
  5. Jika berhasil, server memperbarui hash dan sesi lain dicabut.
  6. UI mengarahkan kembali ke halaman awal sesuai peran.
- **States:**
  - **loading:** tombol simpan nonaktif.
  - **empty:** field wajib belum lengkap.
  - **error:** `400 VALIDATION_ERROR` (password baru tidak memenuhi kebijakan),
    `401 UNAUTHORIZED` (password saat ini salah),
    `409 PASSWORD_REUSED` ("Password sudah dipakai akun lain dengan email ini;
    gunakan password berbeda").
  - **success:** password tersimpan, sesi lain berakhir.
- **API:** `POST /api/v1/auth/change-password`.
- **Catatan:** pengecekan "password tidak boleh sama" dilakukan saat pemilik
  menetapkan password, bukan saat Admin Sekolah membuat akun. Ini mencegah
  admin sekolah lain memakai error tersebut untuk menebak password akun lintas
  sekolah.

## 14. Lupa Password (Minta Tautan Reset)

- **Role:** publik (belum terautentikasi).
- **Entry point:** tautan "Lupa password?" di halaman login.
- **Steps:**
  1. Pengguna mengisi `email`.
  2. UI memanggil `POST /api/v1/auth/forgot-password`.
  3. Server selalu membalas `202` dengan pesan umum, tanpa memberi tahu apakah
     email terdaftar.
  4. Jika ada akun aktif dengan email tersebut, server mengirim satu email per
     akun. Setiap email mencantumkan nama sekolah dan tautan reset khusus akun
     itu, karena password tiap akun berbeda.
  5. UI menampilkan "Jika email terdaftar, tautan reset sudah dikirim."
- **States:**
  - **loading:** tombol kirim nonaktif.
  - **empty:** email wajib diisi.
  - **error:** `400 VALIDATION_ERROR` (format email tidak valid), `429` bila
    rate limit terlampaui.
  - **success:** `202 Accepted` dengan pesan umum.
- **API:** `POST /api/v1/auth/forgot-password`.
- **Catatan:** respons tidak boleh membocorkan keberadaan akun. Pengiriman
  email memerlukan penyedia SMTP yang belum dipilih.

## 15. Reset Password dari Tautan Email

- **Role:** publik; memegang token dari email.
- **Entry point:** tautan di email reset.
- **Steps:**
  1. Pengguna membuka tautan; UI membaca `token` dari URL.
  2. Pengguna mengisi `newPassword` dan konfirmasi.
  3. UI memvalidasi kebijakan password: minimal 10 karakter, huruf besar,
     huruf kecil, angka, dan karakter khusus.
  4. UI memanggil `POST /api/v1/auth/reset-password`.
  5. Server memvalidasi token (berlaku, belum dipakai), menerapkan kebijakan
     password dan aturan "tidak sama dengan akun beremail sama", lalu
     memperbarui password dan mencabut semua sesi akun tersebut.
  6. UI mengarahkan ke login dengan pesan berhasil.
- **States:**
  - **loading:** tombol simpan nonaktif.
  - **empty:** token tidak ada atau field belum lengkap.
  - **error:** `400 INVALID_TOKEN` (token salah/kedaluwarsa/sudah dipakai),
    `400 VALIDATION_ERROR` (password tidak memenuhi kebijakan),
    `409 PASSWORD_REUSED`.
  - **success:** `204 No Content`; password baru aktif.
- **API:** `POST /api/v1/auth/reset-password`.
- **Catatan:** token sekali pakai dan berbatas waktu (usulan 60 menit). Tautan
  reset tidak boleh dipakai untuk login langsung.

## 16. Aktivasi Akun dari Tautan Undangan

- **Role:** publik; memegang token dari email undangan.
- **Entry point:** tautan di email undangan login pertama.
- **Steps:**
  1. Pengguna membuka tautan; UI membaca `token` dari URL.
  2. UI menampilkan form `newPassword` dan konfirmasi.
  3. UI memvalidasi kebijakan password: minimal 10 karakter, huruf besar,
     huruf kecil, angka, dan karakter khusus.
  4. UI memanggil `POST /api/v1/auth/accept-invitation`.
  5. Server memvalidasi token (berlaku, belum dipakai, akun masih `invited`),
     menerapkan kebijakan password dan aturan "tidak sama dengan akun beremail
     sama", lalu menyimpan hash, mengubah status akun menjadi `active`, dan
     menandai token terpakai.
  6. UI mengarahkan ke login dengan pesan "Akun aktif. Silakan masuk."
- **States:**
  - **loading:** tombol simpan nonaktif.
  - **empty:** token tidak ada atau field belum lengkap.
  - **error:** `400 INVALID_TOKEN` (token salah/kedaluwarsa/sudah dipakai),
    `400 VALIDATION_ERROR` (password tidak memenuhi kebijakan),
    `409 PASSWORD_REUSED`.
  - **success:** `204 No Content`; akun aktif dan dapat login.
- **API:** `POST /api/v1/auth/accept-invitation`.
- **Catatan:** token undangan sekali pakai dan berbatas waktu (usulan 7 hari).
  Kirim ulang undangan membuat token lama tidak berlaku. Undangan tidak
  memberi sesi login; pengguna tetap harus login setelah aktivasi.

---

## Peta Alur → Endpoint

| Alur | Endpoint |
|---|---|
| 1. Login | `POST /auth/login`, `GET /auth/me` |
| 2. Konteks sekolah | `GET /auth/me`, `GET /schools`, `GET /schools?id=` |
| 3. Daftar/buat sekolah | `GET /schools`, `POST /schools`, `GET /schools?id=` |
| 4. Ubah sekolah | `GET /schools?id=`, `PATCH /schools?id=` |
| 5. Katalog/aktivasi modul | `GET /modules`, `GET /school-modules?schoolId=`, `PUT /school-modules?schoolId=` |
| 6. Daftar/tambah pengguna | `GET /users?schoolId=`, `POST /users?schoolId=` |
| 7. Ubah/nonaktifkan pengguna | `PATCH /users?id=`, `DELETE /users?id=` |
| 8. Pengguna lintas sekolah | `GET /schools`, `GET/POST/PATCH/DELETE /users` |
| 9. Profil sekolah | `GET /schools?id=`, `PATCH /schools?id=` |
| 10. Logout | `POST /auth/logout` |
| 11. Isolasi tenant | seluruh endpoint terproteksi |
| 12. Audit log | `GET /audit-logs?schoolId=` |
| 13. Ganti password | `POST /auth/change-password` |
| 14. Lupa password | `POST /auth/forgot-password` |
| 15. Reset password | `POST /auth/reset-password` |
| 16. Aktivasi undangan | `POST /auth/accept-invitation` |

## Hal yang Masih Open

| ID | Hal | Dampak UI | Status |
|---|---|---|---|
| Q-MN1-2 | Satu akun multi-sekolah | Tidak ada pemilih sekolah; akun terikat satu sekolah | Terjawab |
| Q-MN1-4 | Super Admin ke data operasional | Super Admin dapat membuka data sekolah; akses tercatat | Terjawab |
| Q-MN1-5 | Admin Sekolah mengubah status sekolah | Field status disembunyikan untuk Admin Sekolah; server menolak 403 | Terjawab: hanya Super Admin |
| — | Undangan/aktivasi akun | Akun baru `invited`; tautan set password per akun | Terjawab |
| Q-MN1-17 | MFA / verifikasi email | Tidak ada di UI | Open |
| — | Kustomisasi peran | Enam peran tetap (termasuk `staf`) | Terjawab |
| Q-MN1-11 | Hak akses `staf` per modul | Belum dirinci; mengikuti penugasan | Open |
| Q-MN1-18 | Modul nonaktif: 403 vs 404 | UI menampilkan modul aktif saja; guard endpoint modul bisnis belum ada | Open |
| Q-MN1-19 | Pengelolaan katalog modul | Hanya baca (`GET /modules`); katalog di-seed | Open |
| Q-MN1-14 | Retensi audit log | Belum ditentukan; UI belum menampilkan kebijakan retensi | Open |
| — | Aturan panjang/kompleksitas password | Min 10, huruf besar/kecil, angka, karakter khusus | Terjawab |
| — | Lupa password | Tautan reset dikirim per akun; token sekali pakai | Terjawab |
| Q-MN1-9 | Penyedia email (undangan + reset) | Belum dipilih; memblokir pengiriman tautan | Open |
| Q-MN1-10 | Masa berlaku token reset | Usulan 60 menit | Perlu konfirmasi |
| Q-MN1-12 | Masa berlaku token undangan | Usulan 7 hari | Perlu konfirmasi |
| Q-MN1-13 | Rate limit undangan/reset | UI menampilkan pesan `429` bila terlalu sering | Open |
| Q-MN1-16 | Batas impor massal pegawai/wali | Form impor perlu batas jumlah per proses | Open |
| Q-MN1-20 | Guard admin terakhir saat `PATCH status=inactive` | Tombol nonaktifkan perlu cegah admin terakhir | Open |
| — | Wali tanpa email | Data dimaster, akun dibuat setelah email diisi | Terjawab |
