# Portal Pelatihan SMM DPMPTSP Kota Semarang

## Publikasi GitHub Pages
1. Buat repository GitHub baru.
2. Unggah semua isi folder ini ke root repository (bukan folder pembungkus).
3. Buka Settings > Pages > Build and deployment > Deploy from a branch.
4. Pilih main dan / (root), lalu Save.

## Mengatur menu
Edit `config.js`. Isi `url` dengan tautan asli dan `embed` dengan tautan pratinjau jika tersedia. Contoh:
- Google Drive file: url `https://drive.google.com/file/d/ID/view`, embed `https://drive.google.com/file/d/ID/preview`
- Google Forms: url tautan responden, embed tautan responden dengan `?embedded=true` (atau `&embedded=true` jika sudah ada query).
- Folder Drive: url `https://drive.google.com/drive/folders/ID`, embed `https://drive.google.com/embeddedfolderview?id=ID#list`.
- Jika embed kosong, menu membuka url di tab baru. Jika keduanya kosong, muncul pemberitahuan.
Pastikan hak akses sesuai audiens dan jangan publikasikan dokumen internal atau data pribadi.

Website statis, tidak membutuhkan backend atau build. Tailwind, Montserrat dan Lucide dimuat melalui CDN sebagaimana referensi, sehingga perlu internet.
