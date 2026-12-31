# Studio Animasi 2.5D

Website studio pembuatan animasi **2.5D** — gambar 2D berlapis seperti diorama
(langit, gunung jauh, bukit, sawah tengah, karakter, rumput foreground) dengan
parallax kamera, sehingga terasa punya kedalaman tanpa mesin 3D.

Dibuat oleh **Yusup Supyana (YZVKZV) & Muse**.

## Fitur v1.0

- Prompt Bahasa Indonesia, satu adegan per baris — hanya karakter yang disebut yang muncul
  (Cecep, Ibu, Rinrin, Andra, Raka, Nini Ratna, Oyen, perempuan, laki-laki)
- Aksi: jalan, lari, mancing, duduk, melambai, menari, makan, menangis, memeluk, mengejar layangan
- Latar berlapis: sawah terasering, saung, sungai kaki bukit, hutan bambu, dapur, pantai, kota, gunung, desa
- Waktu: pagi, siang, senja, maghrib, malam
- Format portrait 720×1280 / landscape 1280×720, durasi 10–120 detik, **24 fps terkunci**
- Kamera: pan parallax, zoom masuk, dolly, diam + slider kekuatan parallax
- Play, scrub, Rekam & Unduh (WebM/MP4 dari browser, tanpa suara), ekspor PNG & JSON
- Subtitle kecil opsional dari dialog dalam tanda kutip, logo YZVKZV
- Tema light cream-gold yang nyaman di mata, tanpa login, nol rupiah

## Render lewat GitHub Actions

Halaman ini deterministik dan menyediakan `window.seekTo(detik)`, jadi workflow
render bisa menangkap frame per frame lalu menggabungkannya dengan ffmpeg.
Parameter URL: `?preset=raka-mancing&format=landscape&t=7`

Preset: `raka-pematang`, `raka-mancing`, `oyen-sawah`, `cecep-ibu`, `ulin-maghrib`, `pantai`.

## Jujur soal hasil

Ini animasi 2.5D prosedural dari kode — bukan 3D sungguhan dan bukan fotorealistik.
Keunggulannya: adegan mengikuti prompt, karakter konsisten, ringan di HP.
