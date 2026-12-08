# Statistika Deskriptif, Simulasi, Pengujian Hipotesis, dan Pengolahan Data Menggunakan EMT
**Nama:** Septi Natasya Kumalasari  
**NIM:** 25030630006  
**Materi:** Aplikasi Komputer (Pekan 13–14)

---

## 1. Statistika Deskriptif dan Pengelompokan Data
* **Data Tunggal (10 Pengukuran):** Diperoleh median $= 999$, rata-rata $= 999{,}9$, simpangan baku sampel $s \approx 2{,}7264$, dan ringkasan lima angka $[997,\; 998,\; 999,\; 1002,\; 1004]$ ($\text{IQR} = 4$). Pendekatan normal memberikan $P(X > 1005) \approx 3{,}07\%$.
* **Data Berkelompok ($n = 648$ Tinggi Badan Pria dalam 8 Kelas):** Kelas modus berada pada $167{,}5\text{--}171{,}5$ ($f = 169$ atau $26{,}08\%$). Dengan titik tengah kelas melalui `fold()`, diperoleh taksiran rata-rata berkelompok $169{,}9012$ dan simpangan baku $5{,}9891$.

---

## 2. Distribusi Peluang, Visualisasi, Regresi, dan Simulasi Monte Carlo
* **Manipulasi Tabel:** Fungsi `readtable()`, `writetable()`, `tablecol()`, `getstatistics()`, dan `selectrows()` digunakan untuk mengelola data numerik maupun kategoris bertoken serta menangani nilai hilang (`NAN`).
* **Distribusi Kontinu & Diskret:** Mencakup pembangkitan sampel dan perhitungan peluang/kuantil pada distribusi normal (`normaldis`), eksponensial (`randexponential`), khi-kuadrat (`qchidis`, `chidis`), binomial (`bindis`, `invbindis`, interval Clopper-Pearson $[0{,}3793;\; 0{,}4412]$), hipergeometrik, dan multinomial (`randmultinomial`).
* **Visualisasi Data:** Meliputi `statplot()`, grafik multi-panel `figure()`, diagram batang 3D, mosaik, lingkaran, bintang, impuls (linear & logaritmik), distribusi empiris (`empdist()`), diagram pencar, dan Q-Q plot.
* **Regresi & Korelasi:** `polyfit(x,y,1)` menghasilkan regresi kuadrat terkecil tak berbobot ($y = 0{,}7333 + 0{,}8121x$) dan berbobot ($y = 4{,}7157 + 0{,}3832x$), dilengkapi korelasi Pearson (`correl`), Spearman (`rankcorrel`), dan koefisien kemencengan $g_1$.
* **Simulasi Monte Carlo:** Simulasi $1.000$ lemparan tiga dadu dibandingkan dengan fungsi rekursif `countways()`; $10.000$ sampel berukuran $n=10$ mengonfirmasi simpangan baku rata-rata sampel ($0{,}3133 \approx 1/\sqrt{10}$) lebih kecil daripada median sampel ($0{,}3683$); serta simulasi proses Wiener (gerak Brown).

---

## 3. Uji Hipotesis, Padanan Sintaks R, dan Pertukaran Data
* **Uji Hipotesis ($\alpha = 0{,}05$):**
  * Uji khi-kuadrat $600$ lemparan dadu ($p = 0{,}4988$) dan uji independensi tabel kontingensi `tabletest()` ($p = 0{,}9907$).
  * Uji-$t$ satu sampel (`ttest`, $p = 0{,}0096$) dan dua sampel independen (`tcomparedata`, $p = 0{,}1149$ sebelum pergeseran vs $p = 0{,}0014$ setelah pergeseran).
  * ANOVA satu arah (`varanalysis`, $p = 0{,}0138$), uji median ($p = 0{,}0242$), uji tanda ($p = 0{,}0547$), dan uji peringkat bertanda Wilcoxon (`wilcoxon`, $p = 0{,}0297$).
* **Padanan R & Pertukaran Berkas:** Operasi vektor (`dup`, `nonzeros`), faktor (`makef`, `tapply`), koleksi `{{...}}`, baca-tulis CSV (`readmatrix`), ekspresi reguler (`strxfind`), pembacaan data daring NIST `Norris.dat` (`urlopen`), dan penyimpanan variabel ke skrip `.e` (`writevar`).

---

## 4. Studi Kasus: Analisis Sebaran dan Deteksi Pencilan Waktu Respons
* **Data Waktu Muat Halaman (ms, $n=16$):** `[112, 118, 121, 125, 127, 130, 132, 134, 135, 138, 141, 145, 149, 152, 185, 210]`
* **Kode EMT:**
```euler
>waktuLatensi=[112, 118, 121, 125, 127, 130, 132, 134, 135, 138, 141, 145, 149, 152, 185, 210];
>latUrut=sort(waktuLatensi); latN=cols(latUrut); latTengah=latN/2;
>latQ1=median(latUrut[1:latTengah]); latMed=median(latUrut);
>latQ3=median(latUrut[(latTengah+1):latN]); latIQR=latQ3-latQ1;
>latPagar=[latQ1-1.5*latIQR, latQ3+1.5*latIQR];
>latPencilan=sum((latUrut<latPagar[1])+(latUrut>latPagar[2]));
>writetable([mean(latUrut), dev(latUrut), latQ1, latMed, latQ3, latIQR], ...
labc=["Rata-rata","Simp. Baku","Q1","Median","Q3","IQR"],wc=12,dc=3)
