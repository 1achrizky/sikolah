# SPP

> **Status:** Proposal — belum ada MoM. Sprint ini disusun dari `../README.md` yang telah disetujui.
> **Increment:** Sprint 5
> **Dokumen sumber:** [`../README.md`](../README.md), khususnya bagian 4, 5, dan 7.

## Objective

Menyediakan pengelolaan tagihan dan pembayaran sekolah per siswa, sehingga Admin Sekolah dapat memantau kewajiban, pembayaran, dan tunggakan, sementara Siswa/Wali dapat melihat tagihan dan riwayat pembayaran.

## Scope

- Daftar dan detail tagihan siswa.
- Pembuatan dan perubahan tagihan (**proposal**).
- Pencatatan pembayaran.
- Perhitungan status tagihan: belum dibayar, sebagian, lunas, jatuh tempo, dibatalkan.
- Daftar tunggakan.
- Tampilan tagihan dan riwayat pembayaran untuk Siswa/Wali (**proposal**).
- Isolasi data keuangan per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul SPP untuk mengelola tagihan dan pembayaran sekolah.
- Wali Siswa dapat mengakses informasi pembayaran dan layanan terkait.
- Data siswa tersedia dari modul Master Siswa.
- Setiap sekolah memiliki data dan pengaturan sendiri.

## Expected Outcome

- Admin Sekolah dapat membuat tagihan dan mencatat pembayaran.
- Status tagihan berubah sesuai pembayaran yang tercatat.
- Tunggakan dapat dilihat per siswa/periode.
- Siswa/Wali hanya dapat melihat tagihan miliknya.
- Pembayaran tidak dapat dicatat pada tagihan sekolah lain.

## Dependencies and Open Questions

**Dependensi:** Sprint 2 (data siswa), Sprint 1 (peran dan isolasi tenant).

**Open questions:**

- Skema tagihan: bulanan, tahunan, sekali bayar, atau kombinasi?
- Apakah tagihan dibuat manual atau otomatis dari skema?
- Apakah pembayaran dicatat manual, melalui transfer, atau payment gateway?
- Apakah pembayaran sebagian diperbolehkan?
- Apakah kelebihan bayar diperbolehkan?
- Apakah ada diskon, beasiswa, atau keringanan?
- Apakah kuitansi/bukti pembayaran diperlukan?
- Apakah pengingat tagihan dikirim otomatis?
- Apakah denda keterlambatan diterapkan?
- Mata uang dan pembulatan nominal belum ditetapkan (asumsi proposal: Rupiah, bilangan bulat).
- Apakah satu siswa dapat memiliki beberapa wali yang melihat tagihan?

## Out of Scope

- Payment gateway dan rekonsiliasi bank.
- Akuntansi umum, jurnal, dan laporan keuangan lengkap.
- Penggajian dan pembayaran honor guru.
- Pengingat otomatis via email/WhatsApp.
- Denda dan bunga keterlambatan.

## Documents

- [`MoM.md`](MoM.md)
- [`Technical/UI_Flow.md`](Technical/UI_Flow.md)
- [`Technical/API_Contract.md`](Technical/API_Contract.md)
- [`Technical/Work_Items/Backend.md`](Technical/Work_Items/Backend.md)
- [`Technical/Work_Items/Frontend.md`](Technical/Work_Items/Frontend.md)
