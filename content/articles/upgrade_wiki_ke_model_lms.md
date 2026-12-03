---
title: Upgrade wiki ke Model LMS
categories:
  - wiki
  - lms
  - artikel
---
**Meng-upgrade wiki menjadi sistem mirip LMS (_Learning Management System_) adalah langkah yang sangat menarik, dan bisa dilakukan secara bertahap tanpa mengorbankan keunggulan utamanya yang ringan untuk perangkat&#32;_low-end_.**

Karena **STEJ Project** berjalan di atas **GitHub Pages** (yang bersifat _static site_), Anda tidak perlu memakai _platform_ LMS berat seperti Moodle yang membutuhkan server khusus dan membebani RAM ponsel. Anda cukup menambahkan modul edukasi interaktif berbasis JavaScript ringan (_client-side_).

## Fitur LMS Ringan yang Bisa Diterapkan di GitHub Pages

- **Alur Belajar Terstruktur (Modul / Bab):** Susun artikel-artikel sejenis menjadi urutan materi (misalnya: _Bab 1: Mengenal Batasan & Etika_ → _Bab 2: Pencegahan Dini_ → _Bab 3: Prosedur & Konsekuensi Hukum_) lengkap dengan tombol _"Materi Sebelumnya"_ dan _"Materi Selanjutnya"_.
- **Pelacak Progres Belajar (`localStorage`):** Gunakan penyimpanan lokal browser (`localStorage`) untuk menandai artikel mana saja yang sudah selesai dibaca pengguna beserta persentase progresnya—tanpa perlu fitur _login_ atau database server yang rumit.
- **Kuis Interaktif Singkat (Cek Pemahaman):** Tambahkan 3–5 soal studi kasus pilihan ganda di akhir modul (misalnya menebak mana tindakan yang termasuk _flirting_ sehat vs pelecehan nonfisik) menggunakan HTML/JS murni untuk melatih daya nalar pembaca.
- **Sertifikat / Lencana Digital Mandiri:** Setelah pengguna menyelesaikan seluruh modul dan kuis, JS dapat menghasilkan gambar atau halaman bukti kelulusan sederhana secara otomatis di browser pengguna.

## Pertimbangan agar Tetap Ramah Perangkat _Low-End_

- **Hindari&#32;_framework_&#32;berat:** Pertahankan penggunaan HTML, CSS, dan _Vanilla JavaScript_ (tanpa _library_ besar yang memakan memori) agar waktu muat halaman tetap di bawah 1 detik.
- **Pisahkan antara Mode Wiki dan Mode Kelas/Kursus:** Biarkan halaman utama tetap berfungsi sebagai wiki ensiklopedis yang cepat dicari, lalu sediakan menu khusus seperti **"Kurikulum / Kelas Edukasi"** bagi pengunjung yang ingin belajar secara berurutan.

**Jadi artikel di atas bisa digenerate langsung pada kuis di bawahnya. (Rangkumannya)**
