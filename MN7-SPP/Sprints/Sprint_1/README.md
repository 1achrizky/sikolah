# Sprint 1 — SPP

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN7-SPP](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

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

## Acceptance Criteria

- [ ] Admin Sekolah dapat membuat tagihan dan mencatat pembayaran.
- [ ] Status tagihan berubah sesuai pembayaran yang tercatat.
- [ ] Tunggakan dapat dilihat per siswa/periode.
- [ ] Siswa/Wali hanya dapat melihat tagihan miliknya.
- [ ] Pembayaran tidak dapat dicatat pada tagihan sekolah lain.

## Dependencies and Open Decisions

**Dependensi:** MN1-Platform-Foundation (peran dan isolasi tenant), MN2-Master-Siswa (data siswa).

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

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN7-SPP/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
