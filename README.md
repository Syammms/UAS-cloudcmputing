# Bucket Storage (UAS Cloud Computing)
Aplikasi simulasi Bucket Storage berbasis web (HTML + CSS + JavaScript, tanpa backend).
Data disimpan di localStorage browser.

## Struktur
- index.html  : frontend (UI, logika bucket/folder/upload/cari)
- vercel.json : konfigurasi deploy Vercel

## Deploy ke Vercel
1. Buat akun di vercel.com, lalu Add New > Project.
2. Unggah folder ini (atau hubungkan repo GitHub).
3. Framework Preset: Other, tanpa build command. Klik Deploy.
4. Salin URL publik (https://nama-project.vercel.app).

## Deploy ke VPS/web server (Nginx)
1. Salin index.html ke /var/www/html/
2. sudo systemctl restart nginx
3. Buka http://IP-SERVER/

## Backend (agar data dibaca semua browser)
- api/data.js   : GET/POST status bucket, folder, file (Vercel Blob)
- api/upload.js : menyimpan isi file yang diunggah (Vercel Blob)
- package.json  : dependensi @vercel/blob
Setup: Vercel > Project > Storage > Create Database > Blob > Connect to Project, lalu Redeploy.
