# MoM Sprint 1 — Assets (MN10)

> **Sprint path:** `MN10-Assets/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul Assets untuk mengelola data inventaris dan aset sekolah.
2. Setiap sekolah memiliki data sendiri.
3. Admin Sekolah mengelola data administrasi sekolah.
4. Akses dibatasi berdasarkan peran dan sekolah.

## Keputusan yang Sudah Dikonfirmasi

- Modul Assets termasuk cakupan aplikasi.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Aset memiliki kode unik per sekolah.
- Kategori aset dikelola per sekolah.
- Aset dapat ditugaskan kepada satu pengguna aktif.
- Aset memiliki kondisi `good`, `minor_damage`, `major_damage`, dan `lost`.
- Aset memiliki status `available`, `assigned`, dan `retired`.
- Pengembalian aset mencatat waktu dan kondisi.
- Riwayat penugasan dan kondisi disimpan.

## Pertanyaan Terbuka

1. Apakah aset ditugaskan ke pengguna, lokasi, atau keduanya?
2. Apakah master lokasi/ruang diperlukan?
3. Apakah nilai perolehan dan penyusutan diperlukan?
4. Apakah perawatan/servis diperlukan?
5. Apakah pengadaan dan persetujuan diperlukan?
6. Apakah QR/barcode diperlukan?
7. Apakah Guru dapat melihat aset yang ditugaskan?
8. Apakah aset rusak/hilang dihapus atau dihentikan?
9. Apakah foto/dokumen diperlukan?
10. Apakah ekspor laporan diperlukan?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Tetapkan model penugasan aset | Pemilik produk | Open |
| A-02 | Konfirmasi kondisi dan status aset | Pemilik produk | Open |
| A-03 | Konfirmasi kebutuhan perawatan/nilai aset | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
