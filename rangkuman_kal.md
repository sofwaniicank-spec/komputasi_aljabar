1.2 Sistem Persamaan Linear#
Menghitung dan mempelajari solusi persamaan, serta sistem persamaan, tanpa diragukan lagi memainkan peran penting dalam matematika; meskipun kami segera menambahkan bahwa ini bukan satu-satunya hal yang dilakukan para matematikawan! Dalam bab ini, kita akan mengembangkan teori yang pada dasarnya lengkap untuk persamaan matematis yang relatif sederhana: yaitu, persamaan linear.
Hal ini akan menjadi pengantar secara tidak langsung bagi studi aljabar linear kita, karena di balik deskripsi parametrik solusi sistem linear tersirat konsep-konsep ruang vektor seperti subruang, rentangan (span), dan kebebasan linear.

1.2.1 Sistem Persamaan Linear
Definition 1.2.1. Persamaan Linear.  Sebuah ekspresi linear dalam 
peubah tak diketahui (atau variabel) $x_1,x_2, \cdots ,x_n$ adalah ekspresi berbentuk
$a_1x_1 + a_2x_2 + \cdots + a_nx_n,$
dengan $a_1,a_2,...a_n$ adalah bilangan real tetap.
Sebuah persamaan linear dalam peubah $x_1,x_2,..x_n$ adalah persamaan yang dapat disederhanakan—hanya menggunakan penjumlahan dan pengurangan—menjadi bentuk
$a_1x_1+a_2x_2+...=a_nx_n = b,
Diberikan suatu persamaan linear dalam bentuk baku (1.2.1), persamaan tersebut disebut homogen jika,b = 0 dan nonhomogen jika $b \neq 0$ .
Example 1.2.2. Persamaan Linear dan Nonlinear.

1. Tinjau $\sqrt{3}x + \sin(5) = 2z - e^{4}y$.Ini adalah persamaan linear dalam peubah x,y,z
Bentuk bakunya adalah sqrt(3)x + e^(4)y - 2z = -sin(5)Karena ruas kanannya tak nol, persamaan ini bersifat nonhomogen.

2. Persamaan $x^{2}y$ + y^{2}$ = 1 adalah persamaan nonlinear dalam peubah x dan y.
Definition 1.2.3. Sistem Persamaan Linear.  Sebuah sistem persamaan linear (atau sistem linear) adalah himpunan persamaan linear.
Definition 1.2.3. Sistem Persamaan Linear. Sebuah sistem linear disebut homogen jika seluruh persamaannya homogen.Saat menampilkan sistem yang terdiri atas m persamaan dalam n peubah
$x_1,x_2,...a_n$ biasanya kita menuliskan setiap persamaan dalam bentuk baku dan menyelaraskan suku-suku yang bersesuaian ke dalam kolom. 
Remark 1.2.4.  Anda perlu segera membiasakan diri dengan notasi indeks ganda yang digunakan untuk menampilkan sistem linear. Berikut cara memahaminya:
Indeks $i$ pada $a_i_j$ menunjukkan baris ke- $i$ dalam sistem yang ditampilkan, atau secara ekuivalen, persamaan ke- $i$ Indeks $j$ pada $a_i_j$ menunjukkan kolom 
ke- $j$ menunjukkan kolom ke- $j$, untuk $1 \leq j \leq n$.
Definition 1.2.5. Solusi Sistem Linear.  Sebuah solusi persamaan linear
\begin{cases}
a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n &= b_1 \\
a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n &= b_2 \\
\vdots & \\
a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n &= b_m
\end{cases} 
adalah sebuah $n$ -tuple $(s_1, s_2, \dots, s_n)$. yang merupakan solusi dari masing-masing $m$ persamaan dalam sistem tersebut. Kita katakan bahwa $(s_1, s_2, \dots, s_n)$.  memecahkan sistem tersebut.
Example 1.2.6. Solusi Sistem Elementer.  Untuk tiap sistem berikut, tentukan himpunan solusinya.
\begin{cases}
x - y = 0 \\
x - y = 1
\end{cases}

1.2.1.1 Representasi Matriks dari Sistem Linear
Definition 1.2.7. Representasi Matriks dari Sistem Linear. 

 Jika $A$
 adalah matriks koefisien dari suatu sistem persamaan linear dan $B$
 adalah vektor konstanta, maka kita akan menuliskan $LS$ ($A,b) 
 sebagai ungkapan singkat untuk sistem persamaan linear tersebut, yang akan kita sebut sebagai representasi matriks dari sistem linear.
 Example 1.2.8. Notasi untuk sistem persamaan linear.  Sistem persamaan linear
\documentclass{article}
\usepackage{amsmath}
\begin{document}

$$\begin{matrix}2x_{1}+4x_{2}-3x_{3}+5x_{4}+x_{5}=9\\ 3x_{1}+x_{2}+x_{4}-3x_{5}=0\\ -2x_{1}+7x_{2}-5x_{3}+2x_{4}+2x_{5}=-3\end{matrix}$$

Memiliki matriks koefisien 
A = \begin{bmatrix}
2 & 4 & -3 & 5 & 1 \\
3 & 1 & 0 & 1 & -3 \\
-2 & 7 & -5 & 2 & 2
\end{bmatrix}

dan vektor konstanta
b = \begin{bmatrix} 9 \\ 0 \\
dan sehingga akan direferensikan sebagai $LS$ ($A,b$)
Definition 1.2.9. Matriks Augmentasi.
Matriks augmentasi merepresentasikan semua informasi penting dalam sistem persamaan, karena nama-nama variabel telah diabaikan, dan satu-satunya koneksi dengan variabel adalah lokasi koefisien mereka dalam matriks. Perlu diperhatikan bahwa matriks augmentasi hanyalah sebuah matriks, dan bukan sistem persamaan. Namun, matriks augmentasi selalu terkait dengan suatu sistem persamaan, dan sebaliknya.
Example 1.2.10. Matriks augmentasi.  Berikut adalah sistem berikut dengan 3 persamaan dalam 3 variabel.
\begin{cases}
x_1 - x_2 + 2x_3 = 1 \\
2x_1 + x_2 + x_3 = 8 \\
x_1 + x_2 = 5
\end{cases}

Berikut adalah matriks augmentasinya.
\left[\begin{array}{ccc|c}
1 & -1 & 2 & 1 \\
2 & 1 & 1 & 8 \\
1 & 1 & 0 & 5
\end{array}\right]
Computation 1.2.11. Matriks Augmentasi.  Sage memiliki metode matriks, .augment(), yang akan menggabungkan dua matriks, berdampingan asalkan keduanya memiliki jumlah baris yang sama. Metode yang sama akan memungkinkan Anda untuk mengaugmentasi matriks dengan vektor kolom, seperti yang dijelaskan dalam Definition 1.2.9, asalkan jumlah entri dalam vektor sesuai dengan jumlah baris untuk matriks. 
A = matrix(QQ, 3, 3, [[1, -1, 2],
                      [2,  1, 1],
                      [1,  1, 0]])
b = vector(QQ, [1, 8, 5])
M = A.augment(b)
M

$$x_1 + x_2 + x_3 + x_4 + x_5 = 15$$
$$2x_1 + x_2 + x_3 + x_4 + x_5 = 16$$
$$2x_1 + 2x_2 + x_3 + x_4 + x_5 = 18$$
$$2x_1 + 2x_2 + 2x_3 + x_4 + x_5 = 21$$
$$2x_1 + 2x_2 + 2x_3 + 2x_4 + x_5 = 25$$

$$
\begin{bmatrix}
1 & 1 & 1 & 1 & 1 | 15\\
2 & 1 & 1 & 1 & 1 | 16\\
2 & 2 & 1 & 1 & 1 | 18\\
2 & 2 & 2 & 1 & 1 | 21\\
2 & 2 & 2 & 2 & 1 | 25\\
\end{bmatrix}
$$

$$R_2 = R_2 - 2R_1$$
$$R_3 = R_3 - 2R_1$$
$$R_4 = R_4 - 2R_1$$
$$R_5 = R_5 - 2R_1$$

(2,1,1,1,1|16) -2(1,1,1,1,1|15)
= (0, -1, -1, -1, -1| -14)

(2,2,1,1,1|18) -2(1,1,1,1,1|15)
=(0,0, -1, -1, -1| -12)

(2,2,2,1,1|21) -2(1,1,1,1,1|15)
=(0,0,0, -1, -1|-9)

(2,2,2,2,1|25) -2(1,1,1,1,1|15)
=(0,0,0,0, -1| -5)

$$
\begin{bmatrix}
1 & 1 & 1 & 1 &1 | 15\\
2 &-1 &-1 &-1 &-1 |-14\\
2 & 2 & 1 & 1 &-1 |-12\\
0 & 0 & 0 & -1 &-1 |-9\\
0 & 0 & 0 & 0 & -1 |-5\\
\end{bmatrix}
$$

-X_5 = -5
X_5 = 5

-X_4`- X_5 = -9
-X_4 - 5 = -9 
X_4 = 4

-X_3 - X_4 - X_5 = 12
-X_3 - 4 - = - 12
X_3 = 3

-X_2 - X_3 - X_4 - X_5 = -14
X_2 - 3 - 4 - 5 = - 14
X_2 = 2

X_1 + X_2 + X_3 + X_4 + X_5 = 15
X_1 + 2 + 3 + 4 + 5 = 15
X_1 = 1

X_1 = 1, X_2 = 2, X_3 = 3,  X_4 = 4,  X_5 = 5

$$R_2 = R_2 - 2R_1$$
$$R_3 = R_3 - 2R_1$$
$$R_4 = R_4 - 2R_1$$
$$R_5 = R_5 - 2R_1$$

Metode Invers 

$$2x_1 - x_1) = 16 - 15 x_1 = 1$$
$$2x_2 - x_2) = 18 - 16 x_2 = 16$$
$$2x_3 - x_3) = 21 - 18 x_3 = 3$$
$$2x_4 - x_4) = 25 - 21 x_4 = 4$$

1 + 2 + 3 + 4 + x_5 = 15
$$10 +  x_5 + x_5 =  15 x_5 = 5$$

Hasil akhir

 $$x_1 = 1,  x_2 = 2, x_3 = 3, x_4 = 5$$


1. Determinan Matriks 𝐴

Determinan matriks 5×5 dapat dihitung dengan metode ekspansi kofaktor pada baris pertama

det(A)= $aC_{11} + bC_{12} + cC_{13} + dC_{14} + eC_{15}$
dengan:

C_ij = $(-1)^{i+j}$ M_ij

Sehingga:

$\det(A) = aM_{11} - bM_{12} + cM_{13} - dM_{14} + eM_{15}$
Contoh:

$$M_{11} =
\begin{vmatrix}
g & h & i & j \\
l & m & n & o \\
q & r & s & t \\
v & w & x & y
\end{vmatrix}$$

2. Adjoin Matriks 𝐴

Adjoin dari matriks 𝐴 adalah transpose dari matriks kofaktor

$\text{adj}(A) = (C_{ij})^T$$$
\text{adj}(A) =
\begin{bmatrix}
C_{11} & C_{21} & C_{31} & C_{41} & C_{51} \\
C_{12} & C_{22} & C_{32} & C_{42} & C_{52} \\
C_{13} & C_{23} & C_{33} & C_{43} & C_{53} \\
C_{14} & C_{24} & C_{34} & C_{44} & C_{54} \\
C_{15} & C_{25} & C_{35} & C_{45} & C_{55}
\end{bmatrix}
$$


3. Invers Matriks 𝐴

jika det $\det(A) \neq 0$ maka invers matriks 𝐴 dapat dihitung dengan rumus:
$A^{-1} = \frac{1}{\det(A)} \cdot \text{adj}(A)$



Materi 4: Teori Fundamental dan Fondasi Sistem Persamaan Linear
Sebelum melakukan komputasi tingkat lanjut menggunakan operasi baris elementer, kita perlu memahami terlebih dahulu karakteristik struktur aljabar dari Sistem Persamaan Linear (SPL). Pemahaman teori ini penting agar kita dapat menentukan efisiensi algoritma pemrograman saat menyelesaikan masalah multivariabel.

Konsep Dasar Persamaan Linear
Secara matematis, persamaan linear dengan $n$ jumlah variabel (x_1,x_2,...,x_$n$)
merupakan sebuah persamaan yang dapat dikonversi ke dalam format baku berikut:
$$
a_1x_1 + a_2x_2 + \cdots + a_nx_n = b
$$
Dalam pemodelan data, komponen di atas dibagi menjadi tiga bagian utama:

- **Variabel / Peubah**: Elemen $x_1, x_2, \ldots, x_n$ merupakan nilai tidak diketahui yang ingin dicari oleh sistem komputer.

- **Koefisien**: Nilai $a_1, a_2, \ldots, a_n$ adalah konstanta atau bilangan riil tetap yang terikat langsung di depan variabel.

- **Konstanta Ruas Kanan**: Nilai $b$ merupakan konstanta riil murni hasil dari persamaan.

## Klasifikasi Berdasarkan Sifat Persamaan

Kita dapat mengelompokkan persamaan matematika ke dalam beberapa kategori berdasarkan perilaku variabel dan nilai konstanta ruas kanannya:

1. **Sistem Homogen**: Terjadi apabila nilai konstanta di ruas kanan sama dengan nol ($b = 0$).

2. **Sistem Non-Homogen**: Terjadi apabila nilai konstanta di ruas kanan tidak sama dengan nol ($b \neq 0$).

3. **Persamaan Non-Linear**: Kondisi di mana suatu persamaan gagal memenuhi syarat linearitas. Ciri utamanya adalah adanya variabel yang memiliki pangkat selain satu (misal: $x^2$), adanya operasi perkalian silang antar variabel bebas (misal: $x_1x_2$), atau variabel tersebut terjebak di dalam fungsi transenden/non-polinomial seperti $\sin(x)$, $\ln(x)$, maupun $e^x$.

---

# Karakteristik dan Sifat Solusi SPL

Sistem Persamaan Linear (SPL) adalah gabungan terstruktur dari beberapa persamaan linear. Ditinjau dari sudut pandang geometri maupun analisis numerik, sebuah SPL selalu terikat pada salah satu dari tiga kemungkinan sifat solusi di bawah ini:

1. **Sistem Tidak Konsisten (Inconsistent System)**: Sistem persamaan yang sama sekali tidak memiliki solusi. Secara visual geometri, garis-garis persamaan di dalam ruang tidak pernah saling berpotongan atau bergerak secara sejajar.

2. **Sistem Konsisten Solusi Tunggal (Unique Solution)**: Sistem persamaan yang memiliki tepat satu pasang nilai variabel yang valid. Kondisi ini terpenuhi jika garis-garis persamaan saling beririsan di satu titik potong koordinat yang spesifik.

3. **Sistem Konsisten Solusi Tak Hingga (Infinite Solutions)**: Sistem persamaan yang memiliki banyak sekali penyelesaian. Hal ini biasanya terjadi jika garis persamaan saling berhimpit satu sama lain, sehingga setiap titik di sepanjang garis merupakan solusi yang valid.

---

# Formulasi Berbasis Struktur Matriks

Untuk mempermudah pemrosesan paralel oleh memori komputer, sekumpulan persamaan linear diubah ke dalam bentuk representasi matriks $[A|b]$:

- **Matriks Koefisien ($A$)**: Wadah dua dimensi berukuran $m \times n$ untuk menyimpan seluruh angka koefisien variabel dari sistem persamaan.

- **Vektor Konstanta ($b$)**: Vektor kolom berukuran $m \times 1$ untuk menampung seluruh nilai di ruas kanan persamaan.

- **Matriks Augmented ($[A|b]$)**: Matriks gabungan yang menempelkan vektor $b$ di sebelah kanan matriks $A$. Matriks augmented inilah yang menjadi objek utama saat mengeksekusi algoritma reduksi baris.

--- 