# MoM Sprint 1 — SPP (MN7)

> **Sprint path:** `MN7-SPP/Sprints/Sprint_1`

> **Catatan penting:** File ini **bukan notulen rapat**. Tidak ada MoM yang tersedia. Isi file ini adalah ringkasan kebutuhan yang diturunkan dari README.

## Status Sumber

| Sumber | Status | Keterangan |
|---|---|---|
| `../../../README.md` | Disetujui | Acuan utama. |
| MoM/notulen sprint | Tidak tersedia | Tidak diisi dengan asumsi sebagai fakta rapat. |
| Kontrak API | Belum tersedia | Akan dibuat ulang oleh agent tech-docs. |

## Kebutuhan yang Diturunkan dari README

1. Aplikasi memiliki modul SPP untuk mengelola tagihan dan pembayaran sekolah.
2. Wali Siswa dapat mengakses informasi pembayaran.
3. Data siswa berasal dari modul Master Siswa.
4. Data keuangan harus terpisah antar-sekolah.
5. Akses dibatasi berdasarkan peran.

## Keputusan yang Sudah Dikonfirmasi

- Modul SPP termasuk cakupan aplikasi.
- Wali Siswa memiliki akses terhadap informasi pembayaran.
- Stack teknis belum ditentukan.

## Usulan yang Belum Disetujui

- Tagihan dibuat manual oleh Admin Sekolah pada sprint ini.
- Nominal disimpan sebagai bilangan bulat Rupiah.
- Status tagihan: `unpaid`, `partial`, `paid`, `overdue`, `cancelled`.
- Pembayaran sebagian diperbolehkan; kelebihan bayar tidak diperbolehkan.
- Status tagihan dihitung dari total pembayaran.
- Pembayaran dicatat manual oleh Admin Sekolah.
- Siswa/Wali hanya dapat melihat tagihan dan pembayaran miliknya.
- Penghapusan tagihan dilakukan dengan status `cancelled`, bukan hapus permanen.

## Pertanyaan Terbuka

1. Skema tagihan apa yang digunakan?
2. Apakah tagihan dibuat otomatis?
3. Apakah payment gateway diperlukan?
4. Apakah pembayaran sebagian dan kelebihan bayar diperbolehkan?
5. Apakah ada diskon/beasiswa/denda?
6. Apakah kuitansi diperlukan?
7. Apakah pengingat otomatis diperlukan?
8. Siapa yang boleh mengubah atau membatalkan pembayaran?
9. Apakah audit trail transaksi keuangan diperlukan?

## Action Items

| ID | Tindakan | Pemilik | Status |
|---|---|---|---|
| A-01 | Tetapkan skema tagihan | Pemilik produk | Open |
| A-02 | Konfirmasi metode pembayaran | Pemilik produk | Open |
| A-03 | Konfirmasi aturan diskon/denda | Pemilik produk | Open |
| A-04 | Review kontrak API sprint ini | Backend + Frontend | Open |
