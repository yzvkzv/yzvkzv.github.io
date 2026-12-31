# Naya Streaming — Avatar VRM Full Body

Prototipe avatar streaming full body untuk Yusup Supyana (YZVKZV) & Muse.

**Live:** https://yzvkzv.github.io/naya-streaming/

## Fitur
- Avatar **VRM full body** di browser: Three.js + `@pixiv/three-vrm` (CDN, tanpa build).
- Tema light krem-emas nyaman mata, panggung cincin emas, orbit/zoom kamera.
- Idle hidup: napas, goyang halus, kedip, senyum; tombol **Sapa** = melambai.
- **Suara wanita (TTS browser, id-ID)** membaca komentar dari antrean, dengan lip-sync kasar + balon teks.
- Tombol **Demo komentar** untuk simulasi chat streaming.
- Ganti avatar: tombol *Ganti .vrm* (file sendiri) atau `?model=<url .vrm>`.

## Jujur soal batasnya
- Model bawaan adalah sample resmi three-vrm (pixiv) — tampilannya 3D stylized, **bukan** fotorealistik seperti Anam. Ganti dengan file `.vrm` sendiri (mis. dari VRoid Studio) untuk karakter Naya versi kamu.
- Komentar YouTube asli **belum** terhubung: butuh YouTube Data API key + liveChatId (jangan taruh API key di repo publik). Prototipe ini demo antrean komentar + input manual dulu.
- Suara wanita bergantung suara TTS yang tersedia di perangkat/browser.

## Teknologi
Three.js 0.160, @pixiv/three-vrm 3.1.0, Web Speech API. Hosting GitHub Pages.
