# Anatomi Tubuh 3D

Halaman model 3D untuk web app Anatomi Tubuh. Berkas statis, tanpa proses build.

## Cara memasang di GitHub Pages
1. Buat repositori publik bernama `anatomi-3d`.
2. Unggah semua isi folder ini, termasuk folder `model`.
3. Buka Settings > Pages, pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
4. Alamatnya menjadi `https://NAMA-AKUN.github.io/anatomi-3d/`.

Pilihan pada alamat: `?jk=p` atau `?jk=l`, `&sistem=darah` (rangka, otot, saraf, darah, napas, cerna, kemih, endokrin, reproduksi, kulit, limfa), `&mode=gelap`.

## Animasi siklus hidup
`siklus.html` memakai `siklus.js`, `siklus.css`, dan `model/manusia.bin`. Pilihan pada alamat: `?tahap=janin` (janin, neonatus, balita, prasekolah, remaja, dewasa, lansia) dan `&mode=gelap`.

## Animasi kesehatan
`kesehatan.html` memakai `siklus.js` dan `siklus.css` yang sama. Isinya lima topik: ibu hamil, ibu dan anak, gizi, penyakit menular, dan penyakit tidak menular. Pilihan pada alamat: `?langkah=tb1` (id langkah sama dengan `TOPIK3D` di `Index.html`) dan `&mode=gelap`.
