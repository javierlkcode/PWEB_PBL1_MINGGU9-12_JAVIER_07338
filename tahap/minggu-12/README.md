# Buku Tamu Kampus

## Identitas
Nama: [ISI NAMA ANDA]
NIM: [ISI NIM ANDA]
Tema: Buku Tamu

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) dan menampilkan respons.
Belum menyimpan data secara permanen dan tidak mengirim email.

## Cara menjalankan
Kebutuhan: XAMPP, Apache, PHP 8.x, mbstring.
Folder: htdocs/buku-tamu
URL: http://localhost/buku-tamu/index.php

## Go-live tanpa XAMPP
Aplikasi dapat dijalankan di hosting yang menyediakan PHP 8.x dan ekstensi
`mbstring`. XAMPP hanya diperlukan untuk menjalankan aplikasi di komputer sendiri;
setelah diunggah, PHP dijalankan oleh server hosting.

1. Buat akun pada layanan hosting PHP (shared hosting) dan siapkan domain atau
   subdomain.
2. Pastikan versi PHP hosting adalah 8.x dan ekstensi `mbstring` aktif.
3. Buka File Manager hosting atau unggah melalui FTP, lalu unggah
   `index.php`, `proses.php`, dan `style.css` ke document root situs
   (biasanya bernama `public_html`). Jangan unggah folder `bukti/` jika tidak
   ingin tangkapan layar ikut dipublikasikan. `latihan.php` hanya untuk latihan
   dan tidak dibutuhkan oleh situs buku tamu.
4. Buka domain situs. Form seharusnya tampil; kirim data valid untuk memeriksa
   respons, lalu coba isian tidak valid untuk memastikan validasi server bekerja.
5. Aktifkan HTTPS dari panel hosting jika tersedia dan gunakan URL HTTPS saat
   membagikan situs.

Tidak perlu membuat database atau mengatur koneksi XAMPP. Sesuai batas aplikasi
saat ini, kiriman hanya ditampilkan sebagai respons dan tidak disimpan permanen
atau dikirim melalui email. Pesan pengunjung juga tidak boleh dianggap sebagai
data yang tersimpan.

## Lingkungan pengujian
Hasil di bawah diperoleh pada Apache 2.4.58 + PHP 8.3.6 (Linux, display_errors=On)
dengan browser Chromium yang dijalankan otomatis. Belum diuji pada XAMPP/Windows.
Status L = lulus, G = gagal.

## Minggu 9: Form HTML

| ID | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W9-01 | Nama kosong; email dan pesan valid; Kirim | Browser menahan, petunjuk pada nama | Tidak ada permintaan POST; fokus ke nama; "Please fill out this field." | L |
| W9-02 | Email `rani`; lainnya valid; Kirim | Browser menahan karena format | Tidak ada permintaan POST; fokus ke email; pesan meminta tanda `@` | L |
| W9-03 | Klik label Nama, Email, Pesan | Fokus berpindah ke kendali terkait | Fokus berturut-turut: `nama`, `email`, `pesan` | L |
| W9-04 | Tab sampai tombol Kirim | Urutan wajar dan fokus terlihat | nama, email, pesan, tombol; outline solid 3px | L |
| W9-05 | Viewport 360 piksel | Muat tanpa gulir horizontal | scrollWidth 360; tepi kanan semua kendali 332 px | L |

Pengamatan tambahan: form valid yang dikirim pada tahap ini menghasilkan 404 karena
`proses.php` belum dibuat. Ini sesuai perkiraan modul; `action` tidak diubah.

URL yang berhasil dibuka (langkah 9.1): http://localhost/buku-tamu/index.php

Bukti: [form](bukti/m9-form.png), [layar 360 px](bukti/m9-360px.png)

### Catatan kerja minggu 9
- Perubahan: membuat `index.php` (form tiga kolom berlabel) dan `style.css`.
- Prediksi: browser menahan isian kosong atau email salah sebelum dikirim.
- Hasil aktual: sesuai pada W9-01 dan W9-02.
- Alasan teknis: atribut `required` dan `type="email"` memicu pemeriksaan bawaan browser.
  `name` menentukan kunci kiriman; `id` dipakai untuk menghubungkan label.

## Minggu 10: Menjalankan PHP

| ID | Input / tindakan | Harapan (prediksi) | Hasil aktual | Status |
|---|---|---|---|---|
| W10-01 | jumlah 1, status aktif | Jumlah pesan: 1; Form siap | Tampil "Jumlah pesan: 1" dan "Form siap." | L |
| W10-02 | jumlah 3 | Jumlah pesan: 3; Form siap | Tampil "Jumlah pesan: 3" dan "Form siap." | L |
| W10-03 | jumlah 3, status tutup | Jumlah pesan: 3; Form ditutup | Tampil "Jumlah pesan: 3" dan "Form ditutup." | L |

Jejak W10-03: `$status` bernilai `"tutup"`, sehingga `$status === "aktif"` bernilai
false dan cabang `else` dijalankan. Angka 3 berasal dari `$jumlah`.
Setelah percobaan, nilai dikembalikan ke jumlah 1 dan status aktif.

HTML respons (View Page Source) tidak lagi memuat kode `<?php`; yang diterima browser
hanya hasil eksekusi, misalnya `<p>Jumlah pesan: 1</p>`.

### Diagnosis titik koma
- Tindakan: menghapus titik koma pada `$jumlah = 1;`.
- Gejala: `Parse error: syntax error, unexpected variable "$status" ... on line 3`
  (status HTTP 200 karena display_errors aktif di lingkungan uji).
- Perbaikan: titik koma dipulihkan. Uji ulang kembali menampilkan hasil W10-01.

### Pengiriman ke penerima sementara
URL: http://localhost/buku-tamu/latihan.php dan http://localhost/buku-tamu/index.php.
Form berisi Rani / rani@example.com / Halo kampus dikirim dengan metode POST ke
`proses.php` (status 200). Tampil "Halaman penerima sudah terbuka"; nama Rani belum
tampil karena `$_POST` belum dibaca. Tautan kembali membuka form.

### Pemeriksaan lingkungan
`cek-lingkungan.php`: Versi PHP 8.3.6; mbstring: tersedia.

Bukti: [latihan](bukti/m10-latihan.png), [penerima](bukti/m10-penerima.png)

### Catatan kerja minggu 10
- Perubahan: menambah `latihan.php` dan `proses.php` sementara.
- Hasil aktual: PHP dijalankan server, form mencapai halaman tujuan.
- Alasan teknis: Apache meneruskan berkas `.php` ke PHP; browser hanya menerima HTML.

## Minggu 11: Membaca POST dan menampilkan output

Pemetaan kunci: `name="nama"` → `$_POST["nama"]`, `name="email"` → `$_POST["email"]`,
`name="pesan"` → `$_POST["pesan"]`.

### Versi belajar satu kolom (langkah 11.2–11.3)

| ID | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W11-01 | Nama `Rani`, lainnya valid | Nama: Rani | 200, tampil "Nama: Rani" | L |
| W11-02 | Nama `" Rani "` | Spasi tepi hilang | Terkirim `nama=+Rani+`; `$nama` menjadi `"Rani"`; tampil "Nama: Rani" | L |
| W11-03 | Buka `proses.php` dari address bar | GET ditolak, 405 | 405, "Gunakan form untuk mengirim data." | L |
| W11-04 | `name` diubah menjadi `nama_lengkap` | Nama kosong | Terkirim `nama_lengkap=Rani`; tampil "Nama:" kosong | L |

Setelah W11-04, `name="nama"` dipulihkan dan kiriman ulang kembali menampilkan "Nama: Rani".

### Versi tiga kolom (langkah 11.4–11.6)

| ID | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W11-05 | Pesan `Halo kampus` | Tiga nilai sesuai | 200; Rani, rani@example.com, Halo kampus | L |
| W11-06 | Pesan `<b>Halo</b>` | Tag tampil sebagai teks | Tampil literal `<b>Halo</b>`; tidak ada elemen `<b>` | L |
| W11-07 | Pesan dua baris | Baris baru terlihat | Tampil dua baris (terkirim sebagai `%0D%0A`) | L |
| W11-08 | `proses.php` dari address bar | GET ditolak | 405 dengan header `Allow: POST` | L |

Data permintaan (dicatat otomatis dari browser): metode POST, isi W11-05
`nama=Rani&email=rani%40example.com&pesan=Halo+kampus`.

Bukti: [normal](bukti/m11-normal.png), [literal](bukti/m11-literal.png)

### Kendala dan perbaikan
- Gejala: pada percobaan pertama W11-04, hasil masih "Nama: Rani" walau `name` sudah diubah.
- Dugaan: halaman lama masih disajikan dari cache PHP (OPcache, `revalidate_freq` 2 detik),
  karena pengujian otomatis memuat halaman segera setelah berkas disimpan.
- Perbaikan: menunggu 3 detik setelah menyimpan, lalu menguji ulang.
- Uji ulang: data permintaan menjadi `nama_lengkap=Rani` dan nama tampil kosong (L).

### Catatan kerja minggu 11
- `??` memberi string kosong bila kunci tidak dikirim.
- `is_string` menolak bentuk selain teks; `trim` merapikan spasi tepi.
- `htmlspecialchars` menyiapkan output untuk HTML; fungsinya berbeda dari `trim`.
- Belum ada validasi isi di server pada versi ini.

## Minggu 12: Validasi, pengujian, dan demonstrasi

### Aturan input (diperiksa di server setelah trim)

| Kolom | Aturan | Contoh gagal |
|---|---|---|
| Nama | Wajib, maksimal 80 karakter | Spasi saja; 81 huruf A |
| Email | Format valid, maksimal 120 karakter | `rani@` |
| Pesan | Wajib, maksimal 500 karakter | Kosong; 501 huruf A |

Respons: sukses 200; gagal validasi 422; bentuk data bukan teks 400; selain POST 405.

### Daftar berkas
- `index.php`: form
- `style.css`: tampilan
- `proses.php`: penerima, validasi, dan respons
- `latihan.php`: latihan PHP minggu 10
- `bukti/`: tangkapan layar

### Prediksi tiga kiriman

| Kiriman | Prediksi | Hasil aktual |
|---|---|---|
| Rani, rani@example.com, Halo kampus | Sukses | 200, tanpa daftar kesalahan |
| Nama 3 spasi, rani@, Halo | 2 kesalahan | 422, dua pesan (nama dan email) |
| Nama dan email valid, pesan 501 huruf A | 1 kesalahan | 422, satu pesan (panjang pesan) |

### Matriks uji

Kondisi uji server: `novalidate` ditambahkan dan ketiga `maxlength` dilepas
sementara, lalu dipulihkan.

| ID | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W12-01 | Rani; rani@example.com; Halo kampus | Sukses, 200 | 200, tiga nilai sesuai | L |
| W12-02 | Nama 3 spasi | Nama ditolak, 422 | 422, "Nama wajib diisi, maksimal 80 karakter." | L |
| W12-03 | Email `rani@` | Email ditolak, 422 | 422, "Email belum valid atau terlalu panjang." | L |
| W12-04a | Pesan kosong | Pesan ditolak, 422 | 422, "Pesan wajib diisi, maksimal 500 karakter." | L |
| W12-04b | Pesan 3 spasi | Pesan ditolak, 422 | 422, pesan yang sama | L |
| W12-05a | Nama 80 huruf A | Lolos | 200, sukses | L |
| W12-05b | Nama 81 huruf A | Ditolak | 422, kesalahan nama | L |
| W12-06a | Pesan 500 huruf A | Lolos | 200, sukses | L |
| W12-06b | Pesan 501 huruf A | Ditolak | 422, kesalahan pesan | L |
| W12-07a | Email 120 karakter (60 a, @, 55 b, .com) | Lolos | 200, sukses | L |
| W12-07b | Email 121 karakter (60 a, @, 56 b, .com) | Ditolak | 422, kesalahan email | L |
| W12-08 | Pesan `<b>Halo</b>` | Tampil literal | 200, tag tampil sebagai teks | L |
| W12-09 | GET langsung ke `proses.php` | 405 | 405, `Allow: POST` | L |
| Gabungan | Nama spasi, `rani@`, Halo | Dua kesalahan | 422, dua pesan | L |
| Opsional | `name="nama[]"` | 400 | 400, "Semua isian harus berupa teks." | L |

### Setelah pemulihan

| ID | Pemeriksaan | Hasil aktual | Status |
|---|---|---|---|
| R-01 | `index.php` sama persis dengan sebelum uji | Sama; `novalidate` tidak ada | L |
| R-02 | Atribut | maxlength 80/120/500 dan required aktif | L |
| R-03 | Nama kosong, email salah, pesan kosong | Browser menahan ketiganya, tanpa POST | L |
| R-04 | Kiriman normal | 200, sukses | L |
| R-05 | Halaman respons pada 360 piksel | Tanpa gulir horizontal | L |

Bukti: [sukses](bukti/m12-sukses.png), [gagal 422](bukti/m12-gagal-422.png),
[respons 360 px](bukti/m12-respons-360px.png)

## Perbaikan
- Gejala: setelah validasi disisipkan (langkah 12.2), kiriman salah berstatus 422
  tetapi halaman masih berjudul "Data berhasil diterima".
- Penyebab: bagian HTML lama belum membaca daftar `$errors`.
- Perubahan: blok `<main>` diganti dengan cabang gagal/sukses (langkah 12.3).
- Uji ulang: nama spasi dan `rani@` menghasilkan "Periksa kembali isian" dengan
  dua pesan dan status 422.

## Keterbatasan yang ditemukan
Pesan berisi baris baru dihitung berbeda oleh browser dan server. Browser menghitung
satu baris baru sebagai 1 karakter, sedangkan server menerimanya sebagai 2 (`\r\n`).
Uji: 498 huruf A, satu baris baru, 1 huruf A (500 menurut browser) ditolak server
dengan status 422. Kode tetap mengikuti modul dan perilaku ini belum diubah.

## Luaran akhir
Tautan repository: [ISI TAUTAN]
Tautan video: [ISI TAUTAN]

## Daftar sebelum pengumpulan

| Pemeriksaan | Status |
|---|---|
| index.php, proses.php, style.css, README tersedia | Sudah |
| Uji normal, gagal, dan batas dicatat | Sudah (lingkungan uji); uji ulang di hosting setelah go-live |
| Atribut sementara telah dipulihkan | Sudah |
| Repository serta video dapat diperiksa | Perlu dilengkapi |
