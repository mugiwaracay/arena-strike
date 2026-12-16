# Arena Strike – FPS vs Bot

Game FPS 3D sederhana yang berjalan di browser. Kamu bertahan melawan gelombang bot di arena beton. Setiap gelombang jumlah bot bertambah, bergerak lebih cepat, dan menembak lebih akurat.

Dibuat dengan HTML, CSS, JavaScript, dan [three.js](https://threejs.org) r149 (sudah disertakan di `lib/`). Tanpa build step, tanpa dependensi, tanpa file audio atau gambar (semuanya dibuat lewat kode).

## Kontrol

| Tombol | Aksi |
| --- | --- |
| W A S D | Bergerak |
| Mouse | Membidik |
| Klik kiri | Menembak (tahan untuk otomatis) |
| R | Isi peluru |
| Spasi | Lompat (peti rendah bisa dinaiki) |
| Shift | Lari |
| Esc | Jeda |

Tembakan ke kepala memberi damage jauh lebih besar. Gelombang yang selesai memberi bonus skor, memulihkan nyawa, dan menambah peluru. Radar di kiri atas menunjukkan posisi bot.

## Menjalankan secara lokal

Cukup buka `index.html` di Chrome, Edge, atau Firefox. Jika browser menolak mengunci kursor dari `file://`, jalankan server lokal:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (misalnya `arena-strike`).
2. Upload semua isi folder ini ke branch `main` (file `index.html` harus berada di root repository).
   ```bash
   git init
   git add .
   git commit -m "Arena Strike"
   git branch -M main
   git remote add origin https://github.com/USERNAME/arena-strike.git
   git push -u origin main
   ```
3. Buka **Settings → Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Game bisa dimainkan di `https://USERNAME.github.io/arena-strike/`.

## Struktur proyek

```
index.html        halaman, HUD, dan menu
css/style.css     tampilan
js/game.js        seluruh logika game
lib/three.min.js  three.js r149 (lisensi MIT: lib/THREE-LICENSE.txt)
.nojekyll         agar GitHub Pages menyajikan file apa adanya
```

## Mengubah game

Konstanta di bagian atas `js/game.js` mengatur kecepatan, ukuran magasin, jumlah bot maksimum, dan tingkat kesulitan (`DIFFICULTY`). Denah arena ada di bagian "Arena" (daftar peti dan dinding).

## Lisensi

MIT. Lihat `LICENSE`.
