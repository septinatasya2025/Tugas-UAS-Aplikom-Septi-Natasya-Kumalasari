# Visualisasi Grafik Dua Dimensi (2D) Menggunakan Euler Math Toolbox (EMT)
**Nama:** Septi Natasya Kumalasari  
**NIM:** 25030630006  
**Materi:** Aplikasi Komputer (Pekan 5–6)

---

## 1. Ringkasan Materi Visualisasi 2D pada EMT

### Grafik Dasar & Pengaturan Jendela Plot
* **Koordinat Layar vs Plot:** Koordinat layar berada pada rentang `0` sampai `1024`, sedangkan koordinat grafik diatur dengan `setplot()`.
* **Menampilkan & Menahan Grafik:** Akhiri `plot2d()` dengan titik dua (`:`) untuk menampilkan grafik langsung di jendela notebook (tersimpan otomatis di folder `images`), atau gunakan `insimg(lines)`. Gunakan `reset()` untuk mengembalikan pengaturan awal.
* **Tata Letak & Rasio:** Perintah `figure()` membagi kanvas menjadi beberapa panel sub-grafik, sedangkan `aspect()` dan `>square` mengatur rasio aspek sumbu.

### Kustomisasi Tampilan, Label, & Interaksi
* **Rentang & Gaya Kurva:** Batas sumbu diatur melalui `a, b` (sumbu-$x$) dan `c, d` (sumbu-$y$). Tampilan garis diatur memakai `style` (`"-"`, `"--"`, `"-."`), `color` (`0..15`, nama warna, atau `rgb(r,g,b)`), dan `thickness`.
* **Multi-Kurva:** Beberapa fungsi dalam satu kanvas digambar memakai flag `>add`, vektor string ekspresi `["f(x)", "g(x)"]`, atau matriks fungsi.
* **Anotasi & LaTeX:** Judul dan label ditambahkan lewat `title`, `xl`, `yl`, `label()`, `labelbox()`, dan `textbox()` yang mendukung Unicode maupun rumus LaTeX.
* **Interaksi:** Flag `>user` mengaktifkan zoom dan geser interaktif; `dragpoints()` dan `dragvalues()` memungkinkan penggeseran titik serta parameter kurva secara langsung.

### Jenis-Jenis Grafik 2D Khusus
* **Plot Data & Poligon:** Vektor $x$ dan $y$ dapat diplot sebagai titik (`>points`), garis bertitik (`>addpoints`), maupun area berarsir (`>filled`, `fillcolor`).
* **Kurva Parametrik & Kompleks:** Dua ekspresi $(x(t), y(t))$ pada selang `xmin` sampai `xmax` membentuk kurva parametrik; matriks bilangan kompleks digambar sebagai kisi pemetaan konformal.
* **Grafik Statistik:** `columnsplot()` untuk diagram batang, `histogram=n` dan `distribution=n` untuk distribusi frekuensi, serta diagram kotak-garis (`boxplot`).
* **Kurva Implisit & Logaritmik:** Persamaan $f(x,y) = c$ atau pertidaksamaan $a \le f(x,y) \le b$ digambar dengan parameter `level` dan `>hue`. Skala logaritmik diatur melalui `logplot=1`, `2`, atau `3`.

---

## 2. Penyelesaian Soal-Soal Latihan

### Soal 1: Titik Potong Dua Kurva
Diberikan dua fungsi matematika:
$$f(x) = x^2 - 4 \quad \text{dan} \quad g(x) = 2x + 1$$
Plot kedua fungsi pada rentang $x \in [-4, 5]$ dan tentukan titik potongnya secara numerik.

**Perintah EMT:**
```euler
>function f(x) &= x^2 - 4;
>function g(x) &= 2*x + 1;
>x1 = solve("f(x)-g(x)", -2)
-1.44948974278
>x2 = solve("f(x)-g(x)", 4)
3.44948974278
>y1 = f(x1), y2 = f(x2)
-1.89897948557
7.89897948557
>plot2d(["f(x)", "g(x)"], -4, 5, color=[blue, red], thickness=2, ...
>  title="Titik Potong Kurva f(x) = x^2 - 4 dan g(x) = 2x + 1");
>function f(x) &= 6 - x^2;
>function g(x) &= x;
>a = solve("f(x)-g(x)", -3)
-3
>b = solve("f(x)-g(x)", 2)
2
>x = linspace(a, b, 200);
>plot2d([x, fliplr(x)], [f(x), fliplr(g(x))], >filled, fillcolor=lightblue, ...
>  a=-4, b=4, c=-10, d=8, title="Luas Daerah Antara Dua Kurva");
>plot2d(["f(x)", "g(x)"], >add, color=[blue, red], thickness=2);
>luas = integrate("f(x)-g(x)", a, b)
20.8333333333
>plot2d([x1, x2], [y1, y2], >points, color=black, style="o#", >add):