# Rogue Character Studio v39 · GitHub Pages

Ekstrak ZIP. Salin semua isi folder hasil ekstraksi ke root repositori, termasuk .nojekyll dan .gitattributes. Pastikan index.html sejajar dengan folder assets, css, js, licenses dan vision. Gunakan Git atau GitHub Desktop untuk mengirim seluruh file ke branch main.

Di Settings → Pages → Build and deployment, pilih Deploy from a branch, main, /(root), lalu Save. Buka alamat yang muncul setelah deployment selesai. Tidak perlu npm atau proses build.

Untuk pengujian lokal jalankan `python -m http.server 8000` dari folder ini lalu buka http://localhost:8000/. Gunakan browser WebGL 2. Membuka index.html langsung melalui file:// tidak didukung.

Aset karakter dimuat sesuai permintaan melalui worker. Analisis foto berjalan di browser dan mengunduh dependensi dari vision saat dibutuhkan. Penggunaan pertama membutuhkan koneksi ke server. Preset lokal terikat ke origin browser. Cadangkan preset dari v38 sebelum berpindah.

Seluruh isi folder situs dapat diakses pengunjung. Jangan simpan foto pribadi atau token di repositori. Pertahankan pemberitahuan di licenses dan kode sumber. Periksa ketentuan distribusi setiap aset sebelum publikasi. Kredit ekspor memuat nama Aris Hadisopiyan dan Rogue Dev Studio.
