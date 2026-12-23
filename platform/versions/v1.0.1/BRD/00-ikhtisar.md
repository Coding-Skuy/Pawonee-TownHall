> Versi: v1.0.1 | Status: draft | Menggantikan: bagian yang disebut di bawah dari v1.0.0 `BRD/00-ikhtisar.md`

# BRD 00 — Ikhtisar Pawonee

Kategori: **AI Cooking Assistant**

## Core bisnis

Pawonee adalah asisten memasak di tangan orang yang memasak setiap hari, baik ibu di rumah maupun pelaku usaha kuliner kecil seperti penjual makanan pinggir jalan.

## Masalah yang diselesaikan

Orang yang memasak harus terus memutuskan mau masak apa dengan bahan, waktu, dan uang yang terbatas. Bahan yang tidak terpakai akhirnya terbuang.

## Pengguna

| Pengguna | Manfaat |
|---|---|
| Ibu dan juru masak keluarga | tahu masakan yang bisa dibuat dari bahan yang ada |
| Pelaku usaha kuliner kecil | memilih menu dan takaran yang hemat bahan |
| Admin konten resep | menjaga mutu bank resep |

## Kebutuhan bisnis inti

- CB-001 Pawonee wajib membantu pengguna memutuskan masakan dari bahan yang tersedia.
- CB-002 Pawonee wajib melayani dua kelompok pengguna: keluarga dan pelaku usaha kuliner kecil.
- CB-003 Rekomendasi wajib mengutamakan bahan yang hampir kedaluwarsa dan bahan grade-2 agar tidak terbuang.
- CB-004 Alergi dan pantangan wajib menyaring rekomendasi tanpa pengecualian.

Kode `CB` (core bisnis) dipakai agar tidak bentrok dengan nomor `BR` di v1.0.0.

## Batas fase MVP

- 12 resep inti grade-2, maksimal 5 rekomendasi.
- Porsi 1 sampai 8 jiwa; profil baku warung 8 jiwa sudah tersedia di v1.0.0.

Resep skala produksi, takaran di atas 8 jiwa, dan hitungan modal per porsi untuk usaha kuliner termasuk core bisnis, tetapi belum masuk MVP dan belum dijadwalkan. Fokus grade-2 adalah pembeda MVP, bukan batas bisnis.

## Sumber pendapatan

Belum ditetapkan di dokumen mana pun.

## Hubungan dengan divisi lain

- Pedaree menyediakan data stok dapur.
- Lumbung menyediakan pasokan dan harga grade-2.
- Pawonee memiliki modul `:shared:pantry-resep` yang juga dipakai Pedaree.

Pawonee tetap punya core bisnis sendiri. Hubungan antar-divisi memperkuat layanannya, bukan menggantikannya.

## Belum diputuskan

- Model pendapatan Pawonee belum ada.
- Data masak belum masuk ke 11 event Titeny, sehingga Titeny belum bisa memberi insight untuk Pawonee.

## Yang tetap berlaku dari v1.0.0

Semua nomor `BR`, angka, metrik, dan aturan autentikasi v1.0.0 tetap berlaku sebagai batas MVP. Dokumen ini hanya menggantikan cara menjelaskan core bisnis dan penggunanya di bagian Konteks.
