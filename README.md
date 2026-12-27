# TOKO SAYUR JUARA — Cloudflare Pages Ready

Project ini sudah dirapikan agar gambar header/footer tampil saat dipublikasikan melalui GitHub dan Cloudflare Pages.

## Perbaikan gambar maskot
- Maskot gambar 1 (laki-laki) tampil di sisi kiri header dan footer.
- Maskot gambar 2 (perempuan) tampil di sisi kanan header dan footer.
- Path gambar menggunakan path absolut dari root: `/assets/images/...`.
- File gambar disertakan di folder `assets/images/` dan nama file disamakan dengan yang dipanggil oleh `index.html`.
- CSS memaksa gambar terlihat (`display`, `visibility`, dan `opacity`) serta menjaga background gambar transparan.

## Struktur repository
Pastikan `index.html` berada langsung di root repository:
- `index.html`
- `styles.css`
- `script.js`
- `assets/images/`
- `_headers`

Jangan mengunggah folder `toko-sayur-juara` sebagai satu folder bertingkat. Unggah ISI folder project ini langsung ke repository GitHub.

## Pengaturan Cloudflare Pages
- Framework preset: None
- Build command: kosong (atau `exit 0`)
- Build output directory: `/` atau `.` sesuai tampilan dashboard
- Root directory: kosong
- Setelah push ke branch production, tunggu deployment selesai lalu lakukan hard refresh browser (Ctrl + Shift + R).

## Catatan
Header/footer tetap menggunakan tema merah maroon dan hitam, judul putih, serta nomor admin yang sudah ada. Tidak ada perubahan pada konten utama toko.


## Revisi ukuran maskot header/footer
Maskot kiri dan kanan diperkecil agar tidak menutupi judul maupun nomor admin. Ukuran responsif desktop, tablet, dan ponsel diterapkan pada kedua banner (header dan footer); konten tengah diberi ruang aman.


## Revisi warna header dan footer
Header dan footer SMK PINTAR kini menggunakan gradasi merah maroon ke hitam, dengan aksen cahaya maroon di bagian tengah. Ukuran dan posisi maskot tetap mengikuti revisi sebelumnya.


## Perbaikan maskot header/footer (mobile)
Maskot dikonversi ke PNG transparan dan memakai path relatif `./assets/images/` agar lebih kompatibel dengan Cloudflare Pages. Ukuran dan posisi responsif diperbaiki agar maskot tidak menabrak teks maupun nomor admin pada layar ponsel.
