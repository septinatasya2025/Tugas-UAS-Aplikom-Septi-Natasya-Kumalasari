# Visualisasi dan Perhitungan Geometri Menggunakan Euler Math Toolbox (EMT)
**Nama:** Septi Natasya Kumalasari  
**NIM:** 25030630006  
**Materi:** Aplikasi Komputer (Pekan 11–12)

---

## 1. Dasar-Dasar Geometri Analitik dan Rasional di EMT
Perhitungan dan visualisasi geometri di EMT menggunakan pustaka `geometry.e` (dan `spherical.e` untuk geometri bola) yang mendukung komputasi numerik maupun simbolik melalui Maxima.

* **Persamaan Garis:** Garis melalui $A(x_1,y_1)$ dan $B(x_2,y_2)$ dinyatakan sebagai vektor $[a,b,c]$ untuk $ax + by = c$. Jarak titik $P(x_0,y_0)$ ke garis tersebut adalah $d(P, g) = \dfrac{|ax_0 + by_0 - c|}{\sqrt{a^2 + b^2}}$.
* **Lingkaran Luar, Lingkaran Dalam, dan Garis Euler:** Memenuhi relasi Euler $OI^2 = R^2 - 2Rr$, serta titik berat $M$, titik tinggi $H$, dan pusat lingkaran luar $O$ terletak segaris dengan perbandingan $MH = 2\,MO$.
* **Trigonometri Rasional (N.J. Wildberger):** Menggantikan jarak dan sudut dengan *quadrance* $Q(A,B) = (x_B - x_A)^2 + (y_B - y_A)^2$ dan *spread* $s = \sin^2\theta$, memenuhi hukum silang $(b + c - a)^2 = 4bc(1 - s_a)$ dan aturan *triple spread*.

---

## 2. Ringkasan Eksplorasi Contoh 1–8
1. **Contoh 1 & 2 (Geometri Numerik & Simbolik Segitiga):** Segitiga sama kaki $A(1,0)$, $B(0,1)$, $C(2,2)$ memiliki luas $1{,}5$, $\angle C = \arccos(4/5) \approx 36^\circ 52' 11{,}63''$, pusat lingkaran luar $O(7/6, 7/6)$ ($R \approx 1{,}1785$), dan pusat lingkaran dalam $P\left(\frac{\sqrt{10}+2}{6}, \frac{\sqrt{10}+2}{6}\right)$ ($r \approx 0{,}5097$).
2. **Contoh 3 (Rumus Heron & Optimasi Luas):** Untuk keliling tetap $a+b+c=d$, luas maksimum dicapai saat segitiga sama sisi ($a=b=c=d/3$).
3. **Contoh 4 (Garis Euler & Parabola Miring):** Titik $H(11/7, 2/7)$, $O(3/14, 5/14)$, dan $M(2/3, 1/3)$ segaris pada $-\frac{x}{14} - \frac{19y}{14} = -\frac{1}{2}$. Tempat kedudukan titik berjarak sama ke fokus $C(1,2)$ dan direktriks $AB$ membentuk parabola miring $y = -3x - \sqrt{70}\sqrt{9-2x} + 26$.
4. **Contoh 5 (Trigonometri Rasional):** Segitiga $3\text{-}4\text{-}5$ memiliki *spread* rasional $s_a = 9/25$; segitiga $A(1,2), B(4,3), C(0,4)$ memiliki $s_b = 49/170$ dan luas $7/2$.
5. **Contoh 6 (Jarak Minimal & Titik Fermat):** Minimum $MA+MB+MC$ dicapai di titik Fermat $F$ (sudut pandang $120^\circ$) jika semua sudut segitiga $<120^\circ$, atau di titik sudut jika ada sudut $\ge 120^\circ$.
6. **Contoh 7 (Bola Dandelin 3D):** Dua bola yang menyinggung kerucut dan bidang pemotong ($a=2$) berpusat di $u = 1/3$ ($r_1 \approx 0{,}1491$) dan $u = 1$ ($r_2 \approx 0{,}4472$); titik singgungnya pada bidang adalah fokus elips irisan kerucut.
7. **Contoh 8 (Geometri Bumi):** Jarak lingkaran besar Tugu Jogja–Monas Jakarta adalah $431{,}57\text{ km}$, dan luas segitiga bola FMIPA UNY–Solo–Semarang adalah $2123{,}64\text{ km}^2$ (kelebihan sudut $10{,}77''$).

---

## 3. Jawaban Latihan Contoh 1: Lingkaran Dalam Segitiga
1. **Titik Singgung Lingkaran Dalam:** Proyeksi $P$ ke ketiga sisi menghasilkan $D_1(0{,}5;\; 0{,}5)$, $D_2(0{,}6325;\; 1{,}3162)$, dan $D_3(1{,}3162;\; 0{,}6325)$.
2. **Jenis Segitiga $D_1D_2D_3$:** **Segitiga sama kaki** ($D_1D_2 = D_1D_3 \approx 0{,}8269$ dan $D_2D_3 \approx 0{,}9670$).
3. **Luas Segitiga Singgung:** $L_{\triangle D_1D_2D_3} = \dfrac{r}{2R} L_{\triangle ABC} \approx 0{,}3243$.
4. **Konkurensi Garis Bagi Sudut:** Selisih titik potong garis bagi di $B$ dan $A$ terhadap $P$ bernilai $[0, 0]$, membuktikan ketiganya berpotongan di $P$.
5. **Jari-Jari Lingkaran Dalam:** Jarak dari $P$ ke $D_1, D_2, D_3$ sama panjang ($r \approx 0{,}5097$) dan tegak lurus sisi.
6. **Luas Lingkaran:** $L_{\text{luar}} \approx 4{,}3633$ dan $L_{\text{dalam}} \approx 0{,}8160$, memenuhi $L = r \cdot s = 1{,}5$, $R = \frac{abc}{4L}$, dan ketaksamaan Euler $R \ge 2r$.

---

## 4. Jawaban Latihan Akhir: Konstruksi dan Teorema Geometri
* **Soal 1 (Segi-$n$ Beraturan):** Koordinat titik sudut $V_k = \left(O_x + r\cos(\varphi + \frac{2\pi k}{n}),\; O_y + r\sin(\varphi + \frac{2\pi k}{n})\right)$ dengan $\varphi = \pi/2$ ($n$ ganjil) atau $\varphi = 0$ ($n$ genap). Segi-$6$ dengan $r=2$ memiliki sisi $2$ dan luas $10{,}3923$.
* **Soal 2 (Parabola Melalui 3 Titik):** Melalui $A(-2,3)$, $B(0,-1)$, $C(3,4)$ diperoleh parabola $y = \frac{11}{15}x^2 - \frac{8}{15}x - 1$ dengan puncak minimum di $(0{,}3636;\; -1{,}0970)$.
* **Soal 3 (Segi-4 Garis Singgung / Teorema Pitot):** Pada trapesium sama kaki $A(0,0), B(8,0), C(5,4), D(3,4)$, keempat garis bagi sudut bertemu di $I(4,2)$ ($r=2$). Syarat segi-4 garis singgung adalah **jumlah** sisi berhadapan sama ($AB + CD = 10 = BC + DA$), bukan hasil kalinya ($16 \neq 25$).
* **Soal 4 (Elips):** Fokus $P(-3,0), Q(3,0)$ dan $MP + MQ = 10$ menghasilkan $\dfrac{x^2}{25} + \dfrac{y^2}{16} = 1$ ($e = 0{,}6$).
* **Soal 5 (Hiperbola):** Fokus $P(-5,0), Q(5,0)$ dan $|MP - MQ| = 6$ menghasilkan $\dfrac{x^2}{9} - \dfrac{y^2}{16} = 1$ ($e = 5/3$, asimtot $y = \pm \frac{4}{3}x$).