# Visualisasi Grafik Tiga Dimensi (3D) Menggunakan Euler Math Toolbox (EMT)
**Nama:** Septi Natasya Kumalasari  
**NIM:** 25030630006  
**Materi:** Aplikasi Komputer (Pekan 7–8)

---

## 1. Ringkasan Materi Visualisasi 3D pada EMT

### Plot Permukaan Dasar & Pengaturan Kamera (`plot3d`)
* **Fungsi Dua Variabel:** `plot3d("f(x,y)")` menggambar permukaan jaring kawat dengan standar kisi `grid=10` dan kerapatan `n=40`. Rentang sumbu diatur memakai `a, b` (sumbu-$x$), `c, d` (sumbu-$y$), atau persegi simetris `r`.
* **Kontrol Kamera & Interaksi:** Flag `>user` mengaktifkan rotasi interaktif dengan tombol panah, `+`/`-` untuk zoom, `a` untuk anaglif, dan `l` untuk arah cahaya. Parameter `distance`, `zoom`, `angle`, `height`, dan `center` mengatur sudut pandang kamera.
* **Plot Polar & Benda Putar:** `>polar` memplot dalam koordinat kutub; `rotate=1` memutar fungsi mengelilingi sumbu-$x$, sedangkan `rotate=2` mengelilingi sumbu-$z$.

### Pewarnaan, Kontur, & Permukaan Implisit
* **Shading & Kontur:** Flag `>hue` mengaktifkan bayangan permukaan, `>spectral` memberikan gradasi warna ketinggian, `>contour` dan `level=...` menambahkan garis kontur, serta `>cp` menampilkan bidang proyeksi kontur di bawah grafik.
* **Permukaan Implisit:** Himpunan solusi $f(x,y,z)=0$ digambar menggunakan parameter `>implicit` atau irisan bidang (`implicit=1` untuk $y$-$z$, `2` untuk $x$-$z$, dan `4` untuk $x$-$y$).

### Permukaan Parametrik, Kurva Ruang, & POV-Ray
* **Permukaan Parametrik & Kurva:** Matriks koordinat ruang $\gamma(t,s) = (x(t,s), y(t,s), z(t,s))$ membentuk objek 3D seperti bola dan simpul *Trefoil*. Flag `>wire` menggambar kurva ruang, `points=true` untuk *point cloud*, `bar=true` untuk diagram batang 3D, dan `>anaglyph` untuk tampilan stereoskopik merah/sian.
* **Rendering POV-Ray (`povray.e`):** Setelah memuat `load povray;`, fungsi `pov3d()` merender permukaan fotorealistis dengan bayangan dan tekstur (`povlook()`). Objek geometris CSG (`povsphere`, `povcylinder`, `povbox`, `povintersection`, `povdifference`) disusun di antara `povstart()` dan `povend()`.

---

## 2. Tugas Modifikasi: Talang Bergelombang Melingkar

### 1. Talang Bergelombang Melingkar Mendatar
$$x(u,v) = (6+u)\cos(v), \quad y(u,v) = (6+u)\sin(v), \quad z(u,v) = u^2 + 0{,}6\sin(4v)$$

```euler
>u=linspace(-2,2,40); v=linspace(0,1.5*pi,80)';
>X=(6+u)*cos(v); Y=(6+u)*sin(v); Z=u^2+0.6*sin(4*v);
>plot3d(X,Y,Z,grid=[10,20],zoom=3.2):
>u=linspace(-1.8,1.8,40); v=linspace(0,3*pi,120)';
>X=(5+u)*cos(v); Y=(5+u)*sin(v); Z=-1.2*v+u^2+0.4*sin(5*v);
>plot3d(X,Y,Z,grid=[10,30],zoom=3.5):
>& solve([2*x + y - z = 3, x - y + 2*z = 5, 3*x + 2*y + z = 10], [x, y, z])
[[x = 2, y = 1, z = 2]]
>plot3d("2*x + y - 3", r=4, >add);
>plot3d("(5 - x + y)/2", r=4, >add);
>plot3d("10 - 3*x - 2*y", r=4):
>f &= 9 - x^2 - y^2; fx &= diff(f, x); fy &= diff(f, y);
>&solve([fx = 0, fy = 0], [x, y])
[[x = 0, y = 0]]
>H &= hessian(f, [x, y]); detH &= determinant(H); detH
4
>plot3d("9 - x^2 - y^2", r=3, >contour, title="Paraboloida Eliptik (Maksimum Lokal di 0,0,9)"):
>f &= 2*x^2 + 2*y^2 - 4; fx &= diff(f, x); fy &= diff(f, y);
>&solve([fx = 0, fy = 0], [x, y])
[[x = 0, y = 0]]
>H &= hessian(f, [x, y]); detH &= determinant(H); detH
16
>plot3d("2*x^2 + 2*y^2 - 4", r=2, >contour, title="Paraboloida: Minimum Lokal di (0,0,-4)"):
>f &= y^2 - x^2; fx &= diff(f, x); fy &= diff(f, y);
>&solve([fx = 0, fy = 0], [x, y])
[[x = 0, y = 0]]
>H &= hessian(f, [x, y]); detH &= determinant(H); detH
-4
>plot3d("y^2 - x^2", r=2, >spectral, >contour, title="Paraboloida Hiperbolik (Titik Pelana)"):