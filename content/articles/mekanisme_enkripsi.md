---
title: 'Mekanisme enkripsi, Evolusi Kriptografi: Dari Klasik hingga Post-Quantum'
categories:
  - Enkripsi
  - Keamanan
  - Wiki
  - Artikel
---
Kriptografi adalah ilmu mengamankan pesan agar hanya bisa dibaca oleh pengirim (**Aku**) dan penerima yang sah (**Teman**). Berikut adalah rangkuman perjalanan empat era kriptografi menggunakan satu pesan contoh yang sama: **PAGI** (dengan urutan abjad A=0, B=1, ..., Z=25).

---

## Ringkasan Perbandingan 4 Era Kriptografi

| Era | Alat / Media | Contoh Algoritma / Mesin | Konsep Utama | Status Keamanan Saat Ini |
| --- | --- | --- | --- | --- |
| **1. Klasik** | Kertas & pena | Caesar Cipher, **Vigenère Cipher** | Pergeseran & substitusi abjad memakai kata kunci berulang. | Sangat mudah ditembus dengan analisis frekuensi. |
| **2. Mekanik** | Roda gigi (rotor) & sakelar | Machina Deciphratoria (Leibniz), Purple, **SIGABA**, Lorenz | Mengotomatisasi sandi klasik dengan roda gigi yang berputar/melompat tiap tombol ditekan. | Sudah ditembus komputer awal (kecuali SIGABA di zamannya). |
| **3. Modern** | Komputer digital (bit 0 & 1) | **AES**, RSA, ECC | Operasi matriks & aljabar pada blok data digital. | **AES-256** masih aman; RSA/ECC rentan komputer kuantum. |
| **4. Post-Quantum** | Komputer digital modern | **ML-KEM (Kyber)**, ML-DSA (Dilithium), **LWE** | Persamaan matematika kisi (lattice) dengan tambahan gangguan acak (noise). | **Aman** dari serangan komputer klasik maupun kuantum. |

---

## 1. Era Klasik: Vigenère Cipher

Menggunakan **kunci simetris** (kata kunci rahasia yang sama diulang sepanjang pesan) dengan operasi penjumlahan **Modulo 26**.

- **Pesan (Aku):** PAGI (P=15, A=0, G=6, I=8)
- **Kunci Rahasia:** KOPI (K=10, O=14, P=15, I=8)

### Proses Enkripsi ((Pesan + Kunci) mod 26)

- **P:** (15 + 10) mod 26 = 25 -> **Z**
- **A:** (0 + 14) mod 26 = 14 -> **O**
- **G:** (6 + 15) mod 26 = 21 -> **V**
- **I:** (8 + 8) mod 26 = 16 -> **Q**
- **Hasil Enkripsi (Ciphertext):** **Z O V Q**

### Proses Dekripsi ((Sandi - Kunci) mod 26)

- **Z (25) - K (10)** = 15 -> **P**
- **O (14) - O (14)** = 0 -> **A**
- **V (21) - P (15)** = 6 -> **G**
- **Q (16) - I (8)** = 8 -> **I**
- **Hasil Dekripsi:** **P A G I**

---

## 2. Era Mekanik: Simulasi Mini-SIGABA

Berbeda dengan Enigma yang putaran rodanya teratur (+1, +2, +3...), **SIGABA** memakai kelompok **Rotor Pengontrol** untuk membuat **Rotor Utama** melompat secara acak.

- **Pesan (Aku):** PAGI (15, 0, 6, 8)
- **Kunci Awal Rotor Utama:** 0
- **Pola Lompatan Rotor Pengontrol:** +2, +5, +1, +4 (posisi geser kumulatif: 2, 7, 8, 12)

### Proses Enkripsi

1. **P (15):** Lompat +2 (posisi 2) -> 15 + 2 = 17 (**R**)
2. **A (0):** Lompat +5 (posisi 7) -> 0 + 7 = 7 (**H**)
3. **G (6):** Lompat +1 (posisi 8) -> 6 + 8 = 14 (**O**)
4. **I (8):** Lompat +4 (posisi 12) -> 8 + 12 = 20 (**U**)

- **Hasil Enkripsi (Ciphertext):** **R H O U**

### Proses Dekripsi

Setel kunci awal ke 0 dengan pola lompatan yang sama, lalu kurangi:

- R (17) - 2 = 15 (**P**)
- H (7) - 7 = 0 (**A**)
- O (14) - 8 = 6 (**G**)
- U (20) - 12 = 8 (**I**)
- **Hasil Dekripsi:** **P A G I**

---

## 3. Era Modern: Simulasi Matriks AES Sederhana

Mengubah pesan dan kunci menjadi **matriks 2x2**, lalu mengacaknya melalui 4 tahap berurutan (dengan aturan **Modulo 26**).

- **Matriks Pesan (PAGI):** Baris 1 = [15, 6] | Baris 2 = [0, 8]
- **Matriks Kunci (KOPI):** Baris 1 = [10, 15] | Baris 2 = [14, 8]

### Proses Enkripsi (Langkah 1 -> 2 -> 3 -> 4)

1. **AddRoundKey (Pesan + Kunci):**
   Baris 1 = [25, 21] | Baris 2 = [14, 16]
2. **SubBytes (Rumus (Angka x 3) + 1 mod 26):**

- 25 x 3 + 1 = 76 mod 26 = **24**
- 21 x 3 + 1 = 64 mod 26 = **12**
- 14 x 3 + 1 = 43 mod 26 = **17**
- 16 x 3 + 1 = 49 mod 26 = **23**
- Hasil Matriks 2: Baris 1 = [24, 12] | Baris 2 = [17, 23]

3. **ShiftRows (Geser Baris Bawah):**

- Baris bawah ditukar posisinya: Baris 1 = [24, 12] | Baris 2 = [23, 17]

4. **MixColumns (Perkalian Matriks Pengacak [2, 1 | 1, 2]):**

- Hasil perkalian: Baris 1 = [71, 41] | Baris 2 = [70, 46]
- Modulo 26: Baris 1 = [19, 15] (T, P) | Baris 2 = [18, 20] (S, U)
- **Hasil Enkripsi (Ciphertext):** **T S P U** (dibaca per kolom dari atas ke bawah)
- **Proses Dekripsi:** Membalik urutan langkah (4 -> 3 -> 2 -> 1) menggunakan operasi inversnya untuk kembali menjadi **PAGI**.

---

## 4. Era Post-Quantum: Simulasi Learning With Errors (LWE)

Menggunakan **kunci asimetris** (Kunci Publik & Kunci Privat) dan menyisipkan **gangguan acak (e = ±1)** agar komputer kuantum tidak bisa menebak polanya.

### Pengaturan Kunci & Pengkodean (mod 100)

- **Kunci Privat (Teman):** s = 3
- **Kunci Publik (Teman):** (A, B) = (7, 22) (dari B = (7 x 3) + 1)
- **Jarak Pengkodean Huruf (Kelipatan 4):** P = 60, A = 00, G = 24, I = 32

### Proses Enkripsi (Aku -> Teman)

Rumus untuk tiap huruf: x = (7 x r) mod 100 dan y = (22 x r + Nilai Huruf + e) mod 100

- **P (60)** dengan r=2, e=+1 -> **(14, 05)**
- **A (00)** dengan r=3, e=-1 -> **(21, 65)**
- **G (24)** dengan r=1, e=+1 -> **(07, 47)**
- **I (32)** dengan r=4, e=-1 -> **(28, 19)**
- **Hasil Enkripsi (Ciphertext):** **(14,05) (21,65) (07,47) (28,19)**

### Proses Dekripsi (Teman -> Aku)

Rumus pemulihan: (y - (x x s)) mod 100, lalu bulatkan ke kelipatan 4 terdekat untuk membuang gangguan ±1:

- **(14, 05):** 05 - (14 x 3) = -37 (+100) = 63 -> dibulatkan ke **60** (**P**)
- **(21, 65):** 65 - (21 x 3) = 02 -> dibulatkan ke **00** (**A**)
- **(07, 47):** 47 - (07 x 3) = 26 -> dibulatkan ke **24** (**G**)
- **(28, 19):** 19 - (28 x 3) = -65 (+100) = 35 -> dibulatkan ke **32** (**I**)
- **Hasil Dekripsi:** **P A G I**
