# SatuLewu PDF untuk Windows

Alat PDF offline untuk pegawai BP2JK Wilayah Kalimantan Tengah. Repositori ini hanya berisi installer. Source code disimpan terpisah.

**[Unduh versi terbaru](https://github.com/bp2jk-kalteng-satulewu-pupr/satulewu-pdf-releases/releases/latest)**: pilih `SatuLewuPDF-Setup-X.Y.Z-x64.exe` di bagian Assets. Tidak perlu akun GitHub.

## Fitur

- Gabung, pisah, ambil, dan putar halaman PDF
- Kompres hasil pindai
- Gambar JPG/PNG ke PDF dan PDF ke JPG
- Cetak PDF dan pindai ke PDF melalui scanner WIA
- Riwayat aktivitas lokal yang bisa dimatikan

Dokumen diproses di komputer pengguna dan tidak dikirim ke internet. Koneksi hanya dipakai untuk memeriksa dan mengunduh pembaruan.

## Memasang

1. Tutup SatuLewu PDF bila sedang terbuka.
2. Jalankan installer di Windows 64-bit. Tidak perlu hak administrator.
3. Aplikasi terpasang di `%LOCALAPPDATA%\SatuLewuPDF` dengan pintasan di desktop dan menu Mulai.

Installer belum memiliki tanda tangan Windows Authenticode, jadi SmartScreen bisa memberi peringatan pada pemasangan pertama. Ikuti kebijakan TI kantor.

## Pembaruan

Mulai v1.2.0, aplikasi memeriksa versi baru tiga detik setelah dibuka. Jika ada, klik **Perbarui**. Aplikasi mengunduh installer, memeriksa SHA-256 dan tanda tangan RSA, memasang, lalu membuka kembali dirinya. Jika ada langkah yang gagal, versi lama tetap dipakai.

Pengguna v1.1.3 ke bawah perlu memasang versi terbaru secara manual satu kali.

## Riwayat versi

| Versi | Perubahan utama |
|---|---|
| 1.2.1 | Notifikasi toast, header dan sidebar baru, pembersihan folder sisa pembaruan |
| 1.2.0 | Tombol Perbarui satu klik dengan verifikasi tanda tangan |
| 1.1.3 | Pemeriksaan pembaruan dari GitHub tanpa login |

Rincian setiap versi ada di [Releases](https://github.com/bp2jk-kalteng-satulewu-pupr/satulewu-pdf-releases/releases).
