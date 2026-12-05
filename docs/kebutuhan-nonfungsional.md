# Kebutuhan Nonfungsional KantinKita

## 1. Pendahuluan

Kebutuhan nonfungsional merupakan persyaratan yang menjelaskan kualitas dan batasan sistem KantinKita dalam menjalankan fungsinya. Kebutuhan ini ditentukan agar sistem dapat digunakan dengan nyaman, aman, dan memiliki kinerja yang baik.

## 2. Daftar Kebutuhan Nonfungsional

### KNF-01 — Kinerja Sistem

Sistem harus dapat menampilkan halaman dan memproses permintaan pengguna dengan waktu respons maksimal 3 detik pada kondisi jaringan normal.

### KNF-02 — Kapasitas Pengguna

Sistem harus mampu melayani minimal 50 pengguna secara bersamaan tanpa menyebabkan kegagalan pada proses utama seperti melihat menu dan melakukan pemesanan.

### KNF-03 — Keamanan Data

Sistem harus melindungi akun pengguna dengan menyimpan password dalam bentuk hash, bukan teks biasa. Selain itu, halaman yang memerlukan autentikasi tidak boleh dapat diakses oleh pengguna yang belum login.

### KNF-04 — Kemudahan Penggunaan

Sistem harus memiliki tampilan yang responsif dan dapat digunakan pada perangkat dengan lebar layar minimal 360 piksel, tanpa menyebabkan elemen utama terpotong atau membutuhkan scroll horizontal.

### KNF-05 — Kompatibilitas Browser

Sistem harus dapat berjalan pada dua versi stabil terbaru dari browser Google Chrome, Mozilla Firefox, dan Microsoft Edge.

### KNF-06 — Pencadangan Data

Data transaksi dan pesanan harus memiliki salinan cadangan minimal satu kali dalam periode 24 jam untuk mengurangi risiko kehilangan data.

## 3. Kesimpulan

Kebutuhan nonfungsional tersebut menjadi acuan kualitas pengembangan KantinKita. Dengan memperhatikan kinerja, kapasitas, keamanan, kemudahan penggunaan, kompatibilitas, dan pencadangan data, sistem diharapkan dapat memberikan pengalaman penggunaan yang baik dan dapat diandalkan.

Catatan: Seluruh angka dan target di atas merupakan persyaratan yang direncanakan untuk proyek, bukan hasil pengujian sistem.
