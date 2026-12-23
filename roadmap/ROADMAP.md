> Versi: v1.0.0 | Status: disetujui | Menggantikan: -

# ROADMAP Pawonee — Rencana ke Depan

Dokumen living. Janji v1.0.0 yang sudah beku tidak diubah di sini; perubahan masa depan dirilis sebagai versi baru.

## v1.0.1 — Koreksi Dokumen (draft)

- Memperjelas core bisnis; tanpa fitur baru. Lihat [README v1.0.1](../platform/versions/v1.0.1/README.md).

## v1.1.0 — Penguatan Rekomendasi

- Tujuan: menaikkan serapan mingguan per keluarga ke 1.800 g dan menekan waste ke bawah 250 g.
- Isi rencana: bonus layu G2-S dinamis per jam, 4 profil baku tambahan (kos, katering kecil), cache resep 14 hari, uji paritas 40 kasus Kotlin lawan TypeScript.
- Prasyarat rilis: M-003 dan M-005 berstatus done selama 4 minggu berturut-turut.

## v2.0.0 — Skala Bank dan Bahasa

- Tujuan: bank resep tumbuh ke 24 dengan tetap lolos evaluasi penuh, dan mode hemat tanpa stok.
- Isi rencana: impor harga Lumbung harian otomatis, daftar belanja gabungan 7 hari, dasbor serapan program 500 keluarga, migrasi web ke SvelteKit dan Bun terbaru selesai sebelum v2.0.0 disetujui.
- Prasyarat rilis: pilot 100 keluarga lulus penuh dan audit konten 12 resep bersih.

## Non-Tujuan Roadmap

- Tidak menduplikasi pencatatan stok inventori; stok tetap milik Pedaree dan hanya dibaca.
- Tidak mengubah kepemilikan `:shared:pantry-resep` keluar dari Pawonee sebelum v2.0.0 disetujui.

## Batasan

Batasan dokumen ini: hanya arah rencana dan prasyarat versi. Keputusan bisnis rinci tiap versi masa depan wajib ditulis ulang di `versions/vX.Y.Z/` masing-masing. Dokumen ini tidak menjadi kontrak API atau acuan pembayaran.
