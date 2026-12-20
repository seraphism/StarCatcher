# Star Catcher — contoh praktik publikasi
Game HTML5/Canvas/JavaScript murni, bukan Phaser. Tidak memakai CDN, npm, atau aset berbayar. Semua aset contoh dibuat untuk materi ini.

## Mainkan Online
- **GitHub Pages:** https://seraphism.github.io/StarCatcher/
- **Repository GitHub:** https://github.com/seraphism/StarCatcher

## Perubahan
- Branch `master`: `starScore` diubah dari `10` menjadi `20` (poin per bintang berlipat ganda).
- Branch `easy-mode`: `speed: 520`, `meteorChance: 0.12`.
- Branch `boss-mode`: mewarisi `hard-mode` (`spawnEvery: 0.45`, `meteorChance: 0.40`), judul `Boss Mode - Serafim`, `duration: 30`.
- Branch `demo-mode`: dibuat dari `boss-mode` via `git switch -c demo-mode`.

## Menjalankan
Ekstrak ZIP. Buka folder di VS Code lalu jalankan index.html dengan Live Server. Alternatif: `python -m http.server 8000` lalu buka http://localhost:8000. index.html juga dapat dibuka langsung untuk contoh ini.

## Kontrol
Panah kiri/kanan atau A/D; tombol layar untuk sentuh. Tangkap bintang +10 poin, meteor mengurangi nyawa. Durasi 60 detik, nyawa 3. Enter atau tombol Mulai ulang mengulang permainan.

## itch.io
Unggah ZIP ini sebagai proyek HTML. Aktifkan “This file will be played in the browser”. Pilih ukuran embed yang sesuai, periksa pratinjau sebelum publikasi. index.html berada di akar ZIP.

## GitHub Pages
Unggah ISI folder ini ke akar repository public milik Anda. Jangan unggah ZIP saja. Settings > Pages > Deploy from a branch > main > /(root) > Save. Tunggu deployment selesai dan buka URL yang GitHub tampilkan.

## Modifikasi
CONFIG pada game.js mengatur durasi, kecepatan, interval kemunculan, peluang meteor, dan poin bintang. Ubah judul pada index.html. Uji lagi setelah perubahan. Untuk game Phaser/webpack, unggah HASIL build, bukan folder src saja.

## Hak penggunaan
Kode dan aset contoh ini boleh dipakai, dimodifikasi dan dipublikasikan untuk pembelajaran. Jangan mengaku sebagai pembuat tunggal jika ketentuan tugas meminta pengungkapan bantuan. Cantumkan perubahan Anda di README.
