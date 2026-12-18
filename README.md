# Rogue Character Studio v39

Rogue Character Studio adalah aplikasi web untuk membuat dan mengekspor karakter 3D. Aplikasi ini berjalan sebagai situs statis, jadi tidak memerlukan npm atau proses build.

## Publikasi dengan GitHub Pages

Pastikan isi situs berada langsung di root repositori, sejajar dengan `index.html`. Sertakan `.nojekyll`, `.gitattributes`, serta folder `assets`, `css`, `js`, `licenses`, dan `vision`. Jika menggunakan ZIP rilis, ekstrak dahulu lalu salin isi folder hasil ekstraksi ke root repositori—jangan menaruhnya di subfolder tambahan.

Di repositori GitHub, buka **Settings → Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu atur branch `master` dan folder `/(root)`, kemudian pilih **Save**. Setelah deployment selesai, buka [halaman Rogue Character Studio](https://rogue-dev-studio.github.io/rogue-character-studio/). Tidak perlu menjalankan proses build.

## Menjalankan secara lokal

Dari root folder situs, jalankan:

```powershell
python -m http.server 8000
```

Kemudian buka <http://localhost:8000/> di browser yang mendukung WebGL 2. Membuka `index.html` langsung melalui `file://` tidak didukung.

## Aset, analisis foto, dan preset

Aset karakter dimuat sesuai kebutuhan. Analisis foto diproses di browser; model yang diperlukan dimuat dari folder `vision` saat fitur digunakan. Penggunaan pertama memerlukan koneksi internet untuk memuat model tersebut.

Preset tersimpan di browser dan terikat pada origin situs. Cadangkan preset dari v38 sebelum berpindah ke v39.

## Lisensi dan privasi

Seluruh isi situs dapat diakses publik. Jangan menyimpan foto pribadi, token, atau data rahasia di repositori. Pertahankan pemberitahuan lisensi di folder `licenses` dan kode sumber, serta periksa ketentuan setiap aset sebelum mendistribusikan hasil ekspor. Ketentuan dan atribusi untuk data motion capture CMU tercantum di `licenses/credits.txt`.

Kredit ekspor mencantumkan Aris Hadisopiyan dan Rogue Dev Studio.
