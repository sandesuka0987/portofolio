# Cara Publish Portofolio ini ke GitHub Pages (Gratis)

Folder ini sudah disiapkan supaya tinggal diupload — nama file utama sudah
diganti jadi `index.html` (wajib untuk GitHub Pages) dan file yang tidak
perlu (shortcut Windows) sudah dibuang.

## Langkah-langkah (lewat browser saja, tidak perlu command line)

1. **Buat akun GitHub** (kalau belum punya) di https://github.com/signup

2. **Buat repository baru**
   - Klik tombol **+** di kanan atas → **New repository**
   - Nama repo bebas, misal `portofolio-sandika`
   - Pilih **Public**
   - Jangan centang "Add a README" (biar kosong)
   - Klik **Create repository**

3. **Upload semua file di folder ini**
   - Di halaman repo yang baru dibuat, klik **uploading an existing file**
     (atau menu **Add file → Upload files**)
   - Drag & drop **semua isi folder ini** (index.html, semua .jpeg, dan
     file `.nojekyll`) ke area upload
   - Scroll ke bawah, klik **Commit changes**

4. **Aktifkan GitHub Pages**
   - Masuk ke tab **Settings** (di repo yang sama)
   - Di sidebar kiri, klik **Pages**
   - Pada **Branch**, pilih `main` dan folder `/ (root)`, lalu **Save**
   - Tunggu 1-2 menit, refresh halaman itu — akan muncul link seperti:
     `https://<username-kamu>.github.io/portofolio-sandika/`

5. **Selesai!** Link itu sudah bisa dibuka siapa saja dan dicantumkan di
   CV/LinkedIn. Setiap kali mau update isi portofolio, tinggal upload ulang
   file yang berubah lewat langkah 3 (atau pakai GitHub Desktop kalau mau
   lebih gampang untuk update berkala).

## Foto yang masih perlu ditambahkan

File HTML ini mereferensikan beberapa foto yang belum ada di folder, jadi
bagian itu nanti tampil kosong/placeholder sampai fotonya ditambahkan
(upload dengan nama file **persis** seperti ini ke repo yang sama):

**Experience**
- `FOTO_EWS.jpg`
- `FOTO_KKK.jpg`
- `FOTO_3D.jpg`
- `FOTO_NETWORK.jpg`

**Featured Works**
- `FOTO_SENTIMEN.jpg`
- `FOTO_EWS_APP.jpg`
- `FOTO_AR.jpg`
- `FOTO_IOT.jpg`
- `FOTO_UNDIAN.jpg`

## Kenapa bukan Google Apps Script?

Apps Script bisa dipakai untuk bikin halaman web (`doGet()` + `HtmlService`),
tapi tidak dirancang untuk situs statis dengan banyak file gambar:
- Apps Script tidak bisa menyimpan file gambar langsung di proyeknya — tiap
  foto harus diupload dulu ke Google Drive lalu dipanggil lewat URL terpisah,
  atau diubah ke base64 (bikin file HTML jadi sangat besar dan lambat).
- File CSS/JS juga harus digabung manual ke dalam file `.html` karena Apps
  Script cuma mengenal ekstensi `.gs` dan `.html`.
- Hasilnya jauh lebih ribet dibanding GitHub Pages, yang tinggal upload
  folder apa adanya dan langsung jalan persis seperti di komputer sendiri.

## Alternatif lain (kalau suatu saat butuh)

- **Netlify** — tinggal drag & drop folder ini ke netlify.com/drop, online
  dalam hitungan detik, tanpa perlu akun GitHub sama sekali.
- **Vercel** — mirip Netlify, sedikit lebih teknis di awal tapi juga gratis.

Custom domain (misal `sandikajayasri.com`) bisa disambungkan ke GitHub Pages
kapan saja lewat menu **Settings → Pages → Custom domain** kalau nanti beli
domain sendiri.
