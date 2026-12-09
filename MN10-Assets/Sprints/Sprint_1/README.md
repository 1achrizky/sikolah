# Sprint 1 — Assets

> **Status:** Planned — proposal awal, belum ada MoM/notulen.
> **Sprint:** 1
> **Menu:** [MN10-Assets](../../README.md)
> **Dokumen sumber:** [`README.md`](../../../README.md), khususnya bagian 4, 5, dan 7.

## Status

Planned

## Source Ticket

- Ticket: `README Project` ([README.md](../../../README.md))
- Category: New Project

## Goal

Menyediakan pengelolaan data inventaris dan aset sekolah, sehingga sekolah dapat mencatat aset, kategori, lokasi, penanggung jawab, kondisi, dan riwayat perubahannya.

## Scope

- Pengelolaan kategori aset.
- Pencatatan data aset dan kode aset.
- Pencarian, filter, dan pagination aset.
- Penugasan aset kepada pengguna (**proposal**).
- Pengembalian aset (**proposal**).
- Pencatatan kondisi aset (**proposal**).
- Riwayat penugasan dan perubahan kondisi (**proposal**).
- Isolasi data aset per sekolah.

## Key Decisions

Keputusan berikut **terkonfirmasi dari README**:

- Aplikasi memiliki modul Assets untuk mengelola data inventaris dan aset sekolah.
- Setiap sekolah memiliki data dan pengaturan sendiri.
- Akses dibatasi berdasarkan peran dan sekolah.
- Admin Sekolah mengelola data administrasi sekolah.

## Acceptance Criteria

- [ ] Admin Sekolah dapat mencatat aset dan kategorinya.
- [ ] Aset dapat dicari berdasarkan kode, nama, kategori, status, dan kondisi.
- [ ] Penugasan aset tercatat dan hanya ada satu penanggung jawab aktif.
- [ ] Kondisi aset dapat diperbarui dan riwayatnya tersimpan.
- [ ] Aset dari sekolah lain tidak dapat diakses.

## Dependencies and Open Decisions

**Dependensi:** MN1-Platform-Foundation (pengguna, peran, isolasi tenant).

**Open questions:**

- Apakah aset dapat ditugaskan kepada pengguna, lokasi, atau keduanya?
- Apakah lokasi/ruang perlu master tersendiri?
- Apakah nilai perolehan, tanggal perolehan, dan penyusutan diperlukan?
- Apakah perlu pencatatan perawatan dan riwayat servis?
- Apakah perlu pengadaan dan persetujuan pembelian?
- Apakah perlu label QR/barcode?
- Apakah Guru dapat melihat aset yang ditugaskan kepadanya?
- Apakah aset yang hilang/rusak berat dapat dihapus atau hanya dihentikan?
- Apakah diperlukan lampiran foto/dokumen?
- Apakah diperlukan ekspor laporan inventaris?

## Out of Scope

- Pengadaan dan persetujuan pembelian.
- Penyusutan akuntansi.
- Perawatan preventif dan jadwal servis.
- Integrasi sensor/IoT.
- Barcode/QR dan aplikasi pemindaian — belum diputuskan.
- Laporan keuangan aset.

## Technical Docs

Technical docs (UI Flow, Data Model, API Contract) belum tersedia di tree ini. Dokumen akan dibuat ulang oleh agent tech-docs pada sprint ini.

## Work Items

Work items belum tersedia. Akan dibuat oleh agent WI-builder setelah technical docs selesai.

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN10-Assets/Sprints/Sprint_1`
- Sumber: `README.md` project
- Open decisions: lihat bagian Dependencies and Open Decisions
- MoM: [MoM.md](MoM.md)

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `README Project` ([README.md](../../../README.md)) | New Project | Sprint_1 |
