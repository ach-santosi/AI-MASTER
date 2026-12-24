# AI Memory Framework (AIMF) — MASTER

MASTER adalah paket kerangka kerja AIMF yang dapat disalin ke repository GitHub milik pengguna. Folder `CHAT GPT/` adalah satu-satunya root kerja AIMF; seluruh file operasional harus berada di dalam folder ini.

## Mulai menggunakan AIMF

Pengguna cukup melakukan penyiapan satu kali:

1. Salin folder `CHAT GPT/` dari repository MASTER ini ke repository GitHub pribadi yang akan menjadi tempat penyimpanan memori.
2. Pastikan integrasi GitHub di ChatGPT telah terhubung dan diberi izin ke repository tersebut. Instruksi proyek tidak dapat memberikan akses GitHub dengan sendirinya.
3. Di aplikasi ChatGPT, buka sidebar kiri **Eksplorasi** → **Proyek**. Buka proyek yang akan digunakan atau buat proyek baru.
4. Di proyek tersebut, pilih menu titik tiga di pojok kanan atas → **Edit instruksi**.
5. Buka [CHATGPT-PROJECT-CONNECTOR-PROMPT.md](./CHATGPT-PROJECT-CONNECTOR-PROMPT.md), salin seluruh prompt, lalu tempelkan ke instruksi proyek dan simpan. Prompt akan mencari repository AIMF secara otomatis di antara repository yang terhubung.
6. Mulai percakapan biasa di dalam proyek tersebut. Pada awal penggunaan, minta ChatGPT melakukan pemeriksaan koneksi dan membaca indeks AIMF. Setelah pemeriksaan awal berhasil, pengguna dapat melanjutkan pekerjaan melalui percakapan biasa.

> **Catatan penting:** langkah koneksi dan izin GitHub adalah prasyarat satu kali. Prompt bukan kredensial, bukan konektor, dan tidak dapat melewati izin aplikasi. Jika integrasi atau izin tidak tersedia, ChatGPT harus menyatakan bahwa repository belum dapat diakses dan tidak boleh mengaku telah membaca atau menyimpan data.

## Isi MASTER

- [Prompt penghubung untuk instruksi Proyek ChatGPT](./CHATGPT-PROJECT-CONNECTOR-PROMPT.md)
- [Panduan penyiapan Proyek ChatGPT](./CHATGPT-PROJECT-SETUP.md)
- [Architecture & Data Schema](./ARCHITECTURE.md)
- [Project Instructions](./PROJECT-INSTRUCTIONS.md)
- [Memory Synchronization & Persistence Protocol](./MEMORY-SYNCHRONIZATION-PERSISTENCE-PROTOCOL.md)
- [Framework Index](./INDEX.md)
- [MASTER Audit Report](./MASTER-AUDIT-2026-12-24.md)

## Pemisahan MASTER dan PERSONAL

Repository MASTER hanya berisi dokumentasi kerangka, protokol, panduan, prompt, dan template generik. Jangan menyimpan riwayat percakapan pribadi, preferensi pribadi, tugas aktif, catatan proyek pribadi, hasil pengujian pribadi, kredensial, atau memori pengguna di sini.

Setiap pengguna menyimpan data operasionalnya di repository terpisah yang dimiliki dan dikendalikannya. Salin folder `CHAT GPT/` ke repository pribadi tersebut; jangan mencampurkan data pribadi ke MASTER.

## Batas kemampuan

AIMF menyediakan prosedur memori eksternal yang dikendalikan pengguna. AIMF tidak memperbesar context window model, tidak otomatis menangkap seluruh percakapan, tidak menjamin semua percakapan lama dapat dipulihkan, dan tidak menjalankan sinkronisasi latar belakang dengan sendirinya. Keberhasilan baca/tulis bergantung pada integrasi GitHub yang benar-benar tersedia, terhubung, dan memiliki izin.

## Prinsip operasional

- Baca memori yang relevan sebelum melanjutkan pekerjaan agar tidak mengulang pembahasan.
- Bedakan transkrip asli, dokumentasi sesi, dan memori operasional.
- Simpan keputusan penting dan checkpoint secara berkala.
- Jangan pernah mengklaim tersimpan atau terverifikasi tanpa pemeriksaan hasil.
- Pertahankan riwayat dan tangani konflik tanpa menimpa perubahan lain.
- Laporkan dengan jujur jika akses atau penyimpanan gagal.
