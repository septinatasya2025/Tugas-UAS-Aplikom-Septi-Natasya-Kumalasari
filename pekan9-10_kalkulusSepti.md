# Kalkulus Diferensial, Integral, dan Deret Menggunakan Euler Math Toolbox (EMT)
**Nama:** Septi Natasya Kumalasari  
**NIM:** 25030630006  
**Materi:** Aplikasi Komputer (Pekan 9–10)

---

## 1. Pendefinisian Fungsi dan Komposisi
EMT bersama Maxima mendukung definisi fungsi secara numerik (`:=`), simbolik fleksibel (`&=`), simbolik murni (`&&=`), maupun fungsi terprogram dengan blok `function ... endfunction` (menggunakan `map` agar menerima input vektor).

### Latihan 1.1: Lima Tipe Fungsi Satu Variabel
1. **Polinom:** $p(x) = x^2 - 3x + 2 \implies p(3) = 2$, vektor `[0,1,2,3,4]` $\mapsto$ `[2, 0, 0, 2, 6]`.
2. **Rasional:** $r(x) = \dfrac{x+1}{x-2}$ (asimtot tegak $x = 2$) $\implies r(0) = -0{,}5$, $r(3) = 4$.
3. **Trigonometri:** $t(x) = \sin(x) \implies t(\pi/6) = 0{,}5$, periode $2\pi$.
4. **Eksponensial:** $e(x) = e^{x/2} \implies e(0) = 1$, $e(2) = e \approx 2{,}71828$.
5. **Logaritma:** $l(x) = \ln(x)$ (domain $x > 0$) $\implies l(1) = 0$, $l(e) = 1$.

```euler
>function p(x) &= x^2 - 3*x + 2; p(3), p(0:4)
>function r(x) &= (x+1)/(x-2); r(0), r(3)
>function t(x) &= sin(x); t(pi/6)
>function e(x) &= exp(x/2); e(0), e(2)
>function l(x) &= log(x); l(1), l(E)