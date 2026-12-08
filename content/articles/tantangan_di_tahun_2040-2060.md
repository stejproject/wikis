---
title: Tantangan di tahun 2040-2060
categories:
  - Keamanan
  - Artikel
  - Wiki
---
Sumbernya ketemu untuk tiap tantangan. Ada satu hal yang perlu diketahui dulu: tidak satu pun sumber ini meramal 2040-2060 secara langsung. Isinya tren yang sudah terukur sampai sekitar 2035 atau 2026.

## **1. Kuantum dan enkripsi**

- NIST merilis standar kriptografi pasca-kuantum pada Agustus 2024. NIST akan menghapus algoritma yang rentan terhadap kuantum dari standarnya pada 2035, dan sistem berisiko tinggi lebih awal. 
- NIST mengingatkan bahwa transisi kriptografi sebelumnya memakan 10 sampai 20 tahun, jadi waktunya sempit.
- Ancaman "harvest now, decrypt later" dijelaskan Europol: data terenkripsi dikumpulkan sekarang untuk dibuka nanti saat kemampuan kuantum tersedia. Menurut Pusat Keamanan Siber Kanada, komputer kuantum yang ada belum cukup kuat untuk memecahkan kriptografi kunci publik.

## **2. AI untuk menyerang dan bertahan**

- Laporan World Economic Forum 2026: 94% responden menilai AI sebagai pendorong perubahan terbesar di keamanan siber.
- 87% responden melaporkan kerentanan terkait AI meningkat pada 2025.

## **3. Penipuan dan identitas palsu**

- Dalam laporan yang sama, penipuan berbasis siber sudah melampaui ransomware sebagai kekhawatiran utama para CEO.
- Dua angka berikut berasal dari perusahaan penyedia layanan verifikasi identitas, jadi anggap sebagai data vendor. Shufti memproyeksikan kenaikan penipuan identitas deepfake sebesar 495% pada 2026 dibanding 2025. Entrust mencatat dokumen palsu digital sudah 57,46% dari seluruh penipuan dokumen.

## **4. Infrastruktur kritis dan rantai pasok**

- ENISA menganalisis 4.875 insiden pada edisi 2025, dan analisis sektoralnya menyoroti titik rawan infrastruktur kritis.
- Studi ENISA tentang serangan rantai pasok menemukan 66% serangan berfokus pada kode milik pemasok.
- Edisi 2026 terbit September 2026. Ringkasan dari Cloud Security Alliance menyebut laporan itu menganalisis 8.257 insiden dan menempatkan ketergantungan digital sebagai tema utama. Saya baca ringkasannya, bukan laporan aslinya.

## **5. Kekurangan tenaga ahli**

- Studi ISC2 2024: tenaga kerja aktif 5,5 juta orang, dengan kesenjangan 4,8 juta secara global.
- Studi 2025 menekankan hal yang lebih halus: kesulitan mendapat keahlian yang dibutuhkan tidak otomatis berarti kekurangan orang. Jadi masalahnya sebagian ada pada kecocokan keahlian.

## **6. Regulasi, khusus Indonesia**

- UU PDP berlaku penuh sejak 17 Oktober 2024.
- Denda administratif paling tinggi 2% dari pendapatan tahunan.
- Aturan pelaksananya baru terbit belakangan. Bisnis.com mencatat UU PDP butuh hampir 4 tahun hingga aturan pelaksananya rampung, dan lembaga pengawas independen masih dianggap perlu. Ini bahan bagus untuk sudut pandang administrasi bisnis.

## Yang Kita lakukan

_Point 1 Untuk pengguna akhir:_ perbarui sistem dan aplikasi secara rutin, pilih layanan yang mengumumkan dukungan kriptografi pasca-kuantum, dan konfirmasi permintaan uang atau data lewat jalur kedua, meskipun suara atau videonya terdengar meyakinkan._&#32;Untuk organisasi:_ data inventaris sistem yang memakai enkripsi RSA atau ECC, terutama untuk data yang harus tetap rahasia bertahun-tahun. Susun rencana migrasi ke standar pasca-kuantum NIST (ML-KEM, ML-DSA, SLH-DSA) dengan tenggat 2035 sebagai acuan. Tinjau keamanan alat AI yang dipakai, dan latih staf mengenali penipuan berbasis AI.

## Kaitan dengan STEJSCAN

STEJSCAN adalah pemindai berbasis web yang berjalan di browser pengguna. Isi file tidak diunggah ke server. Alat ini memeriksa file, URL, hash, dan skrip, lalu memberi penilaian: tidak ada indikasi, mencurigakan, atau berbahaya.

Sebagian tantangan di halaman ini bisa dibantu STEJSCAN pada tingkat dasar:

- **Penipuan dan identitas palsu.** STEJSCAN menganalisis pola phishing pada URL, seperti domain yang meniru merek, alamat IP, dan tautan pendek. Alat ini juga mendeteksi ekstensi ganda seperti `faktur.pdf.exe`.
- **Rantai pasok.** STEJSCAN membaca isi arsip ZIP, APK, dan DOCX untuk mencari file program atau makro tersembunyi tanpa mengekstraknya.
- **Serangan berbantuan AI.** Pola skrip berbahaya, seperti PowerShell terenkripsi dan JavaScript yang diobfuscasi, bisa ditandai. Namun phishing buatan AI yang rapi belum tentu terdeteksi.

Beberapa tantangan di halaman ini tidak ditangani STEJSCAN, yaitu migrasi enkripsi pasca-kuantum, keamanan infrastruktur kritis dan perangkat IoT, kekurangan tenaga ahli, dan kepatuhan UU PDP. Keempatnya menuntut kebijakan, rencana organisasi, dan alat yang berbeda.

STEJSCAN adalah pemindai heuristik. Alat ini tidak punya database signature, tidak memberi perlindungan real-time, dan tidak bisa membuka arsip berpassword. Hasil "tidak ada indikasi" bukan jaminan aman. Untuk file penting, pengguna dianjurkan membuka laporan VirusTotal dari tombol yang tersedia di tiap hasil dan memakai pemindai endpoint atau EDR pada perangkat.

## Pranala

- [NIST, Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [Europol, Harvest Now Decrypt Later](https://www.europol.europa.eu/cms/sites/default/files/documents/Harvest-now-decrypt-later.pdf)
- [WEF, Global Cybersecurity Outlook 2026](https://www.weforum.org/publications/global-cybersecurity-outlook-2026/)
- [ISC2, 2024 Workforce Study](https://www.isc2.org/insights/2024/09/Employers-Must-Act-Cybersecurity-Workforce-Growth-Stalls-as-Skills-Gaps-Widen)
