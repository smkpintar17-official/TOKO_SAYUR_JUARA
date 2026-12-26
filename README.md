# TOKO SAYUR JUARA — Landing Page

Website responsif Toko Sayur Juara — **Murah, Segar & Komplit**, dibuat dengan HTML, CSS, dan JavaScript murni.

## Fitur
- Logo toko menjadi favicon dan identitas header.
- Header/footer merah-putih dengan maskot SMK PINTAR, ajakan pendaftaran, dan tiga nomor admin.
- Poster SPMB tampil sebagai popup saat halaman dibuka; dapat ditutup dengan tombol × atau Escape.
- Galeri foto toko dan produk dari gambar yang diberikan.
- Tombol WhatsApp admin toko: **+62 812-1749-5154**.
- Tiga kartu cabang. Alamat pusat: sebelah Pura Agung Blambangan, Tembokrejo. Alamat cabang 2 dan 3 belum diberikan, sehingga pengunjung diarahkan bertanya ke admin.

## Menjalankan secara lokal
Ekstrak ZIP, buka `index.html` di browser, atau buka folder melalui VS Code dan jalankan dengan ekstensi Live Server.

## Upload ke GitHub
1. Login ke https://github.com/ dan pilih **New repository**.
2. Beri nama `toko-sayur-juara`, lalu buat repository.
3. Pilih **Add file → Upload files**.
4. Ekstrak ZIP ini, unggah seluruh isi folder project, dan pastikan `index.html` berada langsung di root repository.
5. Klik **Commit changes**.

Alternatif melalui terminal:
```bash
git init
git add .
git commit -m "Initial Toko Sayur Juara landing page"
git branch -M main
git remote add origin https://github.com/USERNAME/toko-sayur-juara.git
git push -u origin main
```
Ganti `USERNAME` dengan username GitHub Anda.

## Deploy ke Cloudflare Pages
1. Login ke https://dash.cloudflare.com/.
2. Buka **Workers & Pages → Create application → Pages → Connect to Git**.
3. Hubungkan GitHub jika diminta dan pilih repository `toko-sayur-juara`.
4. Atur production branch `main`, framework preset `None`, build command kosong, dan build output directory `/` atau `.` (root repository).
5. Klik **Save and Deploy**. Cloudflare akan memberikan alamat `*.pages.dev`.
6. Push/commit baru ke branch `main` akan memicu deployment otomatis.

## Mengubah konten
- Nomor WA toko: cari `6281217495154` pada `index.html`.
- Nomor admin SMK: cari `6281249838874` dan `6285338145980`.
- Alamat pusat dan alamat cabang: edit bagian `id="lokasi"` setelah data lengkap tersedia.
- Ganti poster dengan menimpa `assets/images/poster-spmb.webp`.

## Catatan
Project ini sudah disiapkan untuk dihubungkan ke GitHub dan Cloudflare Pages, tetapi belum dipublikasikan ke akun Anda. Login dan otorisasi akun harus dilakukan oleh pemilik akun. Ini adalah landing page informasi; belum ada database stok, harga real-time, atau checkout/transaksi.


## Revisi desain header dan footer
- Banner promosi SMK menggunakan palet hijau segar, putih, krem, dan aksen maroon agar menyatu dengan tema Toko Sayur Juara.
- Maskot perempuan dari sisi kanan gambar referensi ditempatkan di sisi kiri banner.
- Maskot laki-laki dari sisi kiri gambar referensi ditempatkan di sisi kanan banner.
- Maskot diproses dengan latar transparan dan digunakan pada header promosi serta footer promosi.
- Nomor admin dan isi promosi tetap dipertahankan.


## Revisi maskot dan font promosi (27 Desember 2026)
- Maskot kiri pada gambar referensi dipasang di sisi kiri header dan footer.
- Maskot kanan pada gambar referensi dipasang di sisi kanan header dan footer.
- Kedua maskot menggunakan file WebP transparan dari gambar referensi.
- Judul promosi memakai stack font Arial Black/Arial dengan gradasi putih ke hitam.
- Isi promosi, nomor admin, serta tema hijau segar toko tetap dipertahankan.


## Revisi header/footer maroon-putih
- Warna header dan footer diperbarui menjadi gradasi merah maroon dengan highlight putih.
- Maskot kiri dan kanan menggunakan aset transparan; matte putih yang tersambung ke tepi gambar dihapus tanpa menghilangkan detail putih karakter.
- Warna tombol nomor admin disesuaikan ke putih dengan teks maroon.


## Final mascot mapping and maroon-black theme
- Left header/footer mascot uses the exact supplied Image 3 (male shield mascot).
- Right header/footer mascot uses the exact supplied Image 2 (female shield mascot).
- Both promotional strips reference dedicated assets `maskot-smk-pintar-kiri.webp` and `maskot-smk-pintar-kanan.webp`.
- Header/footer use a deep maroon-to-black gradient. Existing dimensions, copy, and admin phone links are retained.


## Revisi terakhir: pemetaan maskot dan judul putih polos
- Gambar 1 yang dikirim pada revisi terakhir dipasang di sisi kiri header dan footer.
- Gambar 2 yang dikirim pada revisi terakhir dipasang di sisi kanan header dan footer.
- Judul “Daftar Segera di SMK PINTAR - SMK 17 MUNCAR” menggunakan warna putih polos tanpa gradasi.
- Tema latar merah maroon dan hitam, font Arial Black, ukuran, dan nomor admin tetap dipertahankan.
