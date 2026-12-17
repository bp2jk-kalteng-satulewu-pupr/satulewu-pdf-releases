# SatuLewu PDF untuk Windows

Alat PDF offline untuk pegawai BP2JK Wilayah Kalimantan Tengah. Repositori ini hanya berisi installer. Source code disimpan terpisah.

> **Versi uji coba.** Semua versi 1.x adalah uji coba sebelum rilis resmi. Silakan dipakai untuk pekerjaan harian, dan laporkan kendala atau masukan ke pengelola aplikasi. Rilis resmi akan dimulai dari v1.0.0 yang baru.

**[Unduh versi terbaru](https://github.com/bp2jk-kalteng-satulewu-pupr/satulewu-pdf-releases/releases/latest)**: pilih `SatuLewuPDF-Setup-X.Y.Z-x64.exe` di bagian Assets. Tidak perlu akun GitHub.

## Panduan

**[Buku panduan SatuLewu PDF (PDF, 1 MB)](Panduan-SatuLewu-PDF.pdf)**: langkah bergambar untuk setiap alat, pengaturan, pembaruan, dan masalah umum. Panduan yang sama ikut terpasang di aplikasi: klik **Panduan** di kanan bawah atau tekan F1.

## Fitur

- Gabung, pisah, ambil, dan putar halaman PDF
- Atur halaman: seret untuk mengurutkan, putar, dan hapus halaman
- Kompres PDF (foto diperkecil, teks tetap tajam) dan kompres hasil scan
- Gambar JPG/PNG ke PDF dan PDF ke JPG
- Proses banyak file sekaligus untuk pisah, putar, kompres, dan ubah ke JPG
- Pratinjau halaman dengan zoom dan tampilan besar
- Cetak PDF dan scan ke PDF melalui scanner WIA
- Menu klik kanan di File Explorer, area notifikasi, dan buka saat Windows menyala (opsional)
- Metadata dokumen dihapus otomatis dari PDF hasil
- Riwayat aktivitas lokal yang bisa dimatikan
- Kolom nama hasil, dan buku panduan bergambar di dalam aplikasi

Dokumen diproses di komputer pengguna dan tidak dikirim ke internet. Koneksi hanya dipakai untuk memeriksa dan mengunduh pembaruan.

## Memasang

1. Tutup SatuLewu PDF bila sedang terbuka.
2. Jalankan installer di Windows 64-bit. Tidak perlu hak administrator.
3. Aplikasi terpasang di `%LOCALAPPDATA%\SatuLewuPDF` dengan pintasan di desktop dan menu Mulai.

Installer belum memiliki tanda tangan Windows Authenticode, jadi SmartScreen bisa memberi peringatan pada pemasangan pertama. Ikuti kebijakan TI kantor.

## Pembaruan

Aplikasi memeriksa versi baru tiga detik setelah dibuka. Jika ada, klik **Perbarui**. Aplikasi mengunduh installer, memeriksa SHA-256 dan tanda tangan RSA, memasang, lalu membuka kembali dirinya. Jika ada langkah yang gagal, versi lama tetap dipakai. Dengan **Pasang pembaruan otomatis** menyala di Pengaturan, versi baru dipasang saat aplikasi ditutup.

Pengguna v1.1.3 ke bawah perlu memasang versi terbaru secara manual satu kali.

## Riwayat versi

| Versi | Perubahan utama |
|---|---|
| 1.4.1 | Buku panduan (tombol Panduan dan F1), sambutan pertama kali, kolom Nama hasil, pratinjau Putar sesuai arah |
| 1.4.0 | Atur halaman, Kompres PDF, pratinjau zoom, proses banyak file, nama hasil dari file asli, hapus metadata |
| 1.3.1 | Tombol dan tabel baru, dialog konfirmasi, teks antarmuka lebih jelas, splash lebih pelan |
| 1.3.0 | Splash baru, ikon sidebar, tarik dan lepas file, pratinjau halaman, menu klik kanan Explorer, pembaruan otomatis |
| 1.2.1 | Notifikasi toast, header dan sidebar baru, pembersihan folder sisa pembaruan |
| 1.2.0 | Tombol Perbarui satu klik dengan verifikasi tanda tangan |
| 1.1.3 | Pemeriksaan pembaruan dari GitHub tanpa login |

Rincian setiap versi ada di [Releases](https://github.com/bp2jk-kalteng-satulewu-pupr/satulewu-pdf-releases/releases).
