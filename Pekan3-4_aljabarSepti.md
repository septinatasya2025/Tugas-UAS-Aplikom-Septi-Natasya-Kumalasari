# Penggunaan Euler Math Toolbox (EMT) untuk Perhitungan Aljabar
**Nama:** Septi Natasya Kumalasari  
**NIM:** 25030630006  
**Materi:** Aplikasi Komputer (Pekan 3–4)

---

## 1. Contoh Pertama
1. **Menyederhanakan bentuk aljabar:** $6x^{-3} y^5 \times (-7x^2 y^{-9})$
   ```euler
   >$&6*x^(-3)*y^5*-7*x^2*y^(-9)

>$&showev('expand((6*x^(-3)+y^5)*(-7*x^2-y^(-9))))
>$& (4*(8 - 6)^2 - 4*3 + 2*8) / (3^1 + 19^0)
>$& expand((2*x + 3*y)*(2*x + y))
>$& factor(x^2 + 12*x + 36)
>$& solve(I = 1/2*s*h, s)
>$& (x^2 + 2*x - 3)/(x^2 - 9) | ratsimp
