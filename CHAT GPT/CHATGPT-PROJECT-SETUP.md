# Panduan Penyiapan AIMF pada Proyek ChatGPT

Panduan ini menjelaskan pemasangan satu kali agar penggunaan sehari-hari cukup melalui percakapan biasa di dalam Proyek ChatGPT.

## Prasyarat

- Pengguna memiliki repository GitHub pribadi untuk data AIMF.
- Folder `CHAT GPT/` dari MASTER sudah disalin ke repository pribadi.
- Integrasi GitHub yang tersedia di akun ChatGPT sudah dihubungkan dan memiliki izin ke repository tersebut.
- Pengguna dapat mengedit instruksi Proyek ChatGPT.

## Langkah pemasangan

1. Buka aplikasi ChatGPT.
2. Pada sidebar kiri, pilih **Eksplorasi**.
3. Pilih **Proyek**.
4. Buka proyek yang ingin digunakan. Jika belum ada, buat proyek baru.
5. Pilih ikon titik tiga di pojok kanan atas proyek.
6. Pilih **Edit instruksi**.
7. Buka file [CHATGPT-PROJECT-CONNECTOR-PROMPT.md](./CHATGPT-PROJECT-CONNECTOR-PROMPT.md).
8. Salin seluruh isi prompt.
9. Tempelkan prompt ke kolom instruksi proyek, lalu simpan. Prompt akan mendeteksi repository AIMF dari repository GitHub yang telah terhubung. Jika ditemukan lebih dari satu kandidat, ChatGPT akan meminta pengguna memilih satu kali.

## Pemeriksaan pertama

Mulai chat di dalam proyek tersebut dan minta:

> Lakukan pemeriksaan awal AIMF. Pastikan akses GitHub ke repository yang tercantum di instruksi, baca dokumen pengendali di folder CHAT GPT/, lalu laporkan apa yang berhasil dibaca dan apa yang belum tersedia. Jangan mengubah file dahulu.

Jika pemeriksaan berhasil, pengguna dapat mulai bercakap seperti biasa. Asisten harus mengambil catatan relevan sebelum melanjutkan pekerjaan dan menyimpan keputusan penting sesuai protokol.

## Jika tidak berhasil

Jika GitHub tidak terhubung atau tidak memiliki izin, prompt tidak dapat mengatasinya. Hubungkan integrasi GitHub dan berikan izin yang diperlukan melalui pengaturan koneksi ChatGPT. Setelah itu, ulangi pemeriksaan awal.

Jika integrasi yang tersedia tidak mendukung operasi baca/tulis yang diperlukan, asisten harus menjelaskan keterbatasan dan menggunakan prosedur manual yang aman. Jangan menyatakan bahwa data telah tersimpan jika belum diverifikasi.

## Batas kemampuan

Penyiapan ini tidak membuat sinkronisasi latar belakang, tidak otomatis mengarsipkan setiap pesan, dan tidak memulihkan percakapan yang tidak tersedia. Pengguna tetap pemilik repository dan dapat memeriksa seluruh file serta commit di GitHub.
