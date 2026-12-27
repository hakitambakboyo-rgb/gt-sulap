# Growtopia Block-to-Seed Receipt & Stock App

## Struktur file (semua di root repository)
```
index.html      aplikasi (HTML + CSS + JavaScript)
manifest.json   pengaturan PWA
sw.js           service worker (cache offline)
icon-192.png    ikon aplikasi
icon-512.png    ikon aplikasi
README.md       panduan
```

## Upload & aktifkan GitHub Pages (3 langkah)
1. Di github.com buat repository baru (Public), misalnya `gt-nota`.
2. Pilih **Add file > Upload files** (atau tautan "uploading an existing file"), unggah semua file di atas langsung ke root (bukan di dalam folder), lalu **Commit changes** ke branch `main`.
3. Buka **Settings > Pages**, pada Source pilih **Deploy from a branch**, pilih `main` dan `/ (root)`, lalu **Save**. Tunggu beberapa menit, buka `https://USERNAME.github.io/gt-nota/`.

Install di HP: Android Chrome > menu > Install app / Tambahkan ke layar utama. iPhone Safari > Bagikan > Tambah ke Layar Utama.

## Uji contoh
Saat pertama dibuka, form sudah berisi Fence 10.000 -> Fence Seed 2.700 (stok awal: Fence 0, Fence Seed 5.000; tarif contoh 25 WL per 1.000 block).
Tekan **Simpan Nota & Update Stok**. Hasil: 250 WL (2 DL 50 WL), yield 27%, stok Fence 10.000, Fence Seed 2.300.
Batalkan nota di tab Riwayat untuk mengembalikan stok.

## Catatan
- Data tersimpan di browser perangkat (localStorage). Export JSON secara berkala.
- Angka memakai format Indonesia: `10.000` = sepuluh ribu, `2,5` = dua setengah.
- Setelah mengubah file, naikkan `VERSION` di `sw.js` (v1 -> v2).
